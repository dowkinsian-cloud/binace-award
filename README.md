import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}# binace-award
its a crypto award platfom and a earning trading platfom
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─────────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────────

enum LedgerType {
  SIGNUP_BONUS
  REFERRAL_BONUS
  DEPOSIT
  WITHDRAWAL
  BOX_CLAIM
  SPIN_WIN
  COURSE_REWARD
  VIDEO_REWARD
  AD_JOIN_BONUS
  LOAN_DISBURSEMENT
  LOAN_REPAYMENT
  COLLATERAL_LOCK
  COLLATERAL_RELEASE
  INVESTMENT_DEBIT
  INVESTMENT_CREDIT
  VIP_SUBSCRIPTION
  CAMPAIGN_ENTRY
  TIP_SENT
  TIP_RECEIVED
  BOT_TRADE_PNL
  ADMIN_ADJUSTMENT
}

enum LedgerStatus {
  PENDING
  COMPLETED
  FAILED
  REVERSED
}

enum DepositStatus {
  PENDING
  CONFIRMED
  FAILED
  EXPIRED
}

enum Chain {
  USDT_TRC20
  USDT_ERC20
  BTC
}

enum BoxTier {
  BRONZE
  SILVER
  GOLD
}

enum LoanStatus {
  REQUESTED
  COLLATERAL_PENDING
  APPROVED
  ACTIVE
  REPAID
  DEFAULTED
  REJECTED
}

enum LoanType {
  STANDARD
  VIP_BTC
}

enum ReferralStatus {
  PENDING
  PAID
  VOID
}

enum SpinOutcome {
  LOSE
  WIN_10
  WIN_40
  WIN_50
  WIN_100
  WIN_400
  WIN_1000
}

// ─────────────────────────────────────────────
// USER
// ─────────────────────────────────────────────

model User {
  id                String   @id @default(cuid())
  email             String   @unique
  passwordHash      String
  username          String   @unique
  role              String   @default("USER") // USER | ADMIN

  referralCode      String   @unique
  referredById      String?
  referredBy        User?    @relation("Referrals", fields: [referredById], references: [id])
  referrals         User[]   @relation("Referrals")

  // Cached balance (source of truth = LedgerEntry). Updated only via ledger service.
  balanceUsd        Decimal  @default(0) @db.Decimal(18, 8)

  accountExpiresAt  DateTime // createdAt + 7 days
  vipSubscribedAt   DateTime?
  isVip             Boolean  @default(false)
  emailVerified     Boolean  @default(false)

  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt

  ledgerEntries     LedgerEntry[]
  deposits          Deposit[]
  claims            Claim[]
  spins             Spin[]
  courseCompletions CourseCompletion[]
  videoRewards      VideoReward[]
  adJoins           AdJoin[]
  loans             Loan[]
  investments       Investment[]
  chatMessages      ChatMessage[]
  tipsSent          Tip[]    @relation("TipSender")
  tipsReceived      Tip[]    @relation("TipReceiver")
  botTrades         BotTrade[]
  sessionLogs       SessionLog[]

  @@index([referredById])
}

// ─────────────────────────────────────────────
// LEDGER (the money system — never bypass this)
// ─────────────────────────────────────────────

model LedgerEntry {
  id             String       @id @default(cuid())
  userId         String
  user           User         @relation(fields: [userId], references: [id])

  type           LedgerType
  status         LedgerStatus @default(COMPLETED)
  amountUsd      Decimal      @db.Decimal(18, 8) // positive = credit, negative = debit
  balanceAfter   Decimal      @db.Decimal(18, 8)

  reference      String?      // e.g. deposit id, spin id, loan id
  idempotencyKey String       @unique
  metadata       Json?

  createdAt      DateTime     @default(now())

  @@index([userId, createdAt])
  @@index([type])
  @@index([reference])
}

// ─────────────────────────────────────────────
// REFERRAL
// ─────────────────────────────────────────────

model Referral {
  id             String         @id @default(cuid())
  referrerId     String
  refereeId      String         @unique
  status         ReferralStatus @default(PENDING)
  bonusUsd       Decimal        @default(5) @db.Decimal(18, 8)
  paidAt         DateTime?
  createdAt      DateTime       @default(now())

  @@index([referrerId])
}

// ─────────────────────────────────────────────
// DEPOSITS
// ─────────────────────────────────────────────

model Deposit {
  id             String        @id @default(cuid())
  userId         String
  user           User          @relation(fields: [userId], references: [id])

  chain          Chain
  address        String
  txHash         String?       @unique
  amountUsd      Decimal       @db.Decimal(18, 8)
  amountCrypto   Decimal       @db.Decimal(18, 8)
  confirmations  Int           @default(0)

  status         DepositStatus @default(PENDING)
  rawPayload     Json?

  createdAt      DateTime      @default(now())
  confirmedAt    DateTime?

  @@index([userId, status])
}

// ─────────────────────────────────────────────
// CLAIMS (5% claim, 1-hour cooldown)
// ─────────────────────────────────────────────

model Claim {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id])
  boxTier      BoxTier
  baseUsd      Decimal  @db.Decimal(18, 8) // 5% of this = reward
  rewardUsd    Decimal  @db.Decimal(18, 8)
  createdAt    DateTime @default(now())

  @@index([userId, createdAt])
}

// ─────────────────────────────────────────────
// SPIN & WIN
// ─────────────────────────────────────────────

model Spin {
  id         String      @id @default(cuid())
  userId     String
  user       User        @relation(fields: [userId], references: [id])
  outcome    SpinOutcome
  rewardUsd  Decimal     @db.Decimal(18, 8)
  seed       String      // audit trail for RNG
  createdAt  DateTime    @default(now())

  @@index([userId, createdAt])
}

// ─────────────────────────────────────────────
// LEARN & EARN + VIDEO REWARDS + AD JOINS
// ─────────────────────────────────────────────

model CourseCompletion {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id])
  courseId     String
  rewardUsd    Decimal  @default(10) @db.Decimal(18, 8)
  completedAt  DateTime @default(now())

  @@unique([userId, courseId])
}

model VideoReward {
  id         String   @id @default(cuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id])
  videoId    String
  rewardUsd  Decimal  @default(5) @db.Decimal(18, 8)
  watchedAt  DateTime @default(now())

  @@unique([userId, videoId])
}

model AdJoin {
  id         String   @id @default(cuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id])
  channel    String   // whatsapp | youtube
  rewardUsd  Decimal  @default(2) @db.Decimal(18, 8)
  createdAt  DateTime @default(now())

  @@unique([userId, channel])
}

// ─────────────────────────────────────────────
// LOANS
// ─────────────────────────────────────────────

model Loan {
  id               String     @id @default(cuid())
  userId           String
  user             User       @relation(fields: [userId], references: [id])

  type             LoanType
  principalUsd     Decimal    @db.Decimal(18, 8)
  collateralUsd    Decimal    @db.Decimal(18, 8)
  collateralTxHash String?
  interestRatePct  Decimal    @db.Decimal(5, 2)

  status           LoanStatus @default(REQUESTED)
  approvedAt       DateTime?
  dueAt            DateTime?
  repaidAt         DateTime?

  createdAt        DateTime   @default(now())

  @@index([userId, status])
}

// ─────────────────────────────────────────────
// INVESTMENTS + CAMPAIGN
// ─────────────────────────────────────────────

model Investment {
  id             String   @id @default(cuid())
  userId         String
  user           User     @relation(fields: [userId], references: [id])
  assetSymbol    String   // BTC, ETH, etc.
  amountUsd      Decimal  @db.Decimal(18, 8)
  entryPriceUsd  Decimal  @db.Decimal(18, 8)
  exitPriceUsd   Decimal? @db.Decimal(18, 8)
  pnlUsd         Decimal? @db.Decimal(18, 8)
  openedAt       DateTime @default(now())
  closedAt       DateTime?
}

// ─────────────────────────────────────────────
// COMMUNITY CHAT + TIPS
// ─────────────────────────────────────────────

model ChatMessage {
  id         String   @id @default(cuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id])
  room       String   @default("general")
  content    String
  createdAt  DateTime @default(now())

  @@index([room, createdAt])
}

model Tip {
  id           String   @id @default(cuid())
  senderId     String
  sender       User     @relation("TipSender", fields: [senderId], references: [id])
  receiverId   String
  receiver     User     @relation("TipReceiver", fields: [receiverId], references: [id])
  amountUsd    Decimal  @db.Decimal(18, 8)
  message      String?
  createdAt    DateTime @default(now())
}

// ─────────────────────────────────────────────
// AI BOT TRADES
// ─────────────────────────────────────────────

model BotTrade {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id])
  symbol      String
  side        String   // BUY | SELL
  price       Decimal  @db.Decimal(18, 8)
  quantity    Decimal  @db.Decimal(18, 8)
  pnlUsd      Decimal? @db.Decimal(18, 8)
  openedAt    DateTime @default(now())
  closedAt    DateTime?
}

// ─────────────────────────────────────────────
// SESSIONS / AUDIT
// ─────────────────────────────────────────────

model SessionLog {
  id         String   @id @default(cuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id])
  ip         String?
  userAgent  String?
  createdAt  DateTime @default(now())
}import { PrismaClient, LedgerType, LedgerStatus, Prisma } from '@prisma/client'
import { z } from 'zod'

const prisma = new PrismaClient()

// Amount is always in USD (Decimal as string to avoid float errors)
export const CreditInput = z.object({
  userId: z.string().min(1),
  type: z.nativeEnum(LedgerType),
  amountUsd: z.string().regex(/^-?\d+(\.\d{1,8})?$/), // e.g. "5.00", "-10.50"
  reference: z.string().optional(),
  idempotencyKey: z.string().min(8),
  metadata: z.record(z.any()).optional(),
  status: z.nativeEnum(LedgerStatus).optional(),
})

export type CreditInput = z.infer<typeof CreditInput>

/**
 * Apply a single ledger entry atomically.
 * - Rejects duplicate idempotencyKey (safe to retry).
 * - Updates cached balance on User within the same transaction.
 * - Prevents negative balance on debits.
 */
export async function applyLedgerEntry(input: CreditInput) {
  const data = CreditInput.parse(input)
  const amount = new Prisma.Decimal(data.amountUsd)

  return prisma.$transaction(async (tx) => {
    // 1. Duplicate check
    const existing = await tx.ledgerEntry.findUnique({
      where: { idempotencyKey: data.idempotencyKey },
    })
    if (existing) return existing // idempotent replay

    // 2. Load user with row lock (via serializable transaction behavior)
    const user = await tx.user.findUnique({
      where: { id: data.userId },
      select: { id: true, balanceUsd: true },
    })
    if (!user) throw new Error(`User not found: ${data.userId}`)

    // 3. Compute new balance
    const newBalance = user.balanceUsd.add(amount)
    if (newBalance.lessThan(0)) {
      throw new Error(`Insufficient balance. Would go negative: ${newBalance.toString()}`)
    }

    // 4. Create ledger row
    const entry = await tx.ledgerEntry.create({
      data: {
        userId: data.userId,
        type: data.type,
        status: data.status ?? LedgerStatus.COMPLETED,
        amountUsd: amount,
        balanceAfter: newBalance,
        reference: data.reference,
        idempotencyKey: data.idempotencyKey,
        metadata: data.metadata ?? {},
      },
    })

    // 5. Update cached balance
    await tx.user.update({
      where: { id: data.userId },
      data: { balanceUsd: newBalance },
    })

    return entry
  })
}

/** Credit convenience wrapper */
export async function credit(input: Omit<CreditInput, 'amountUsd'> & { amountUsd: string }) {
  if (new Prisma.Decimal(input.amountUsd).lessThan(0)) {
    throw new Error('Use `debit()` for negative amounts')
  }
  return applyLedgerEntry(input)
}

/** Debit convenience wrapper (passes a positive number, stores negative) */
export async function debit(input: Omit<CreditInput, 'amountUsd'> & { amountUsd: string }) {
  const dec = new Prisma.Decimal(input.amountUsd)
  if (dec.lessThan(0)) throw new Error('Pass a positive amount to debit()')
  return applyLedgerEntry({ ...input, amountUsd: `-${dec.toString()}` })
}

/** Get current balance from cached field (fast reads) */
export async function getBalance(userId: string) {
  const u = await prisma.user.findUnique({
    where: { id: userId },
    select: { balanceUsd: true },
  })
  if (!u) throw new Error('User not found')
  return u.balanceUsd
}

/** Recompute balance from ledger (for reconciliation jobs) */
export async function reconcileBalance(userId: string) {
  const entries = await prisma.ledgerEntry.findMany({
    where: { userId, status: LedgerStatus.COMPLETED },
    select: { amountUsd: true },
  })
  const total = entries.reduce(
    (acc, e) => acc.add(e.amountUsd),
    new Prisma.Decimal(0),
  )
  await prisma.user.update({
    where: { id: userId },
    data: { balanceUsd: total },
  })
  return total
}import { credit, debit } from '@/lib/ledger'
import { LedgerType } from '@prisma/client'

// Signup bonus
await credit({
  userId: user.id,
  type: LedgerType.SIGNUP_BONUS,
  amountUsd: '5.00',
  idempotencyKey: `signup-${user.id}`,
})

// Referral bonus (paid to referrer on referee's first deposit)
await credit({
  userId: referrerId,
  type: LedgerType.REFERRAL_BONUS,
  amountUsd: '5.00',
  reference: `referee:${refereeId}`,
  idempotencyKey: `referral-${refereeId}`,
})

// Spin win
await credit({
  userId: user.id,
  type: LedgerType.SPIN_WIN,
  amountUsd: '40.00',
  reference: spinId,
  idempotencyKey: `spin-${spinId}`,
})

// User requests withdrawal (debit immediately, credit back if payout fails)
await debit({
  userId: user.id,
  type: LedgerType.WITHDRAWAL,
  amountUsd: '25.00',
  reference: withdrawalId,
  idempotencyKey: `wd-${withdrawalId}`,
})'use client'

import { useState } from 'react'
import { useRouter, useSearchParams } from 'next/navigation'

export default function RegisterPage() {
  const router = useRouter()
  const params = useSearchParams()
  const presetReferral = params.get('ref') ?? ''

  const [form, setForm] = useState({
    email: '',
    username: '',
    password: '',
    referralCode: presetReferral,
    acceptedTerms: false,
  })
  const [error, setError] = useState<string | null>(null)
  const [loading, setLoading] = useState(false)

  async function onSubmit(e: React.FormEvent) {
    e.preventDefault()
    setError(null)
    setLoading(true)
    try {
      const res = await fetch('/api/auth/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(form),
      })
      const data = await res.json()
      if (!res.ok) throw new Error(data.error || 'Registration failed')
      // Bounce to login with success message
      router.push('/login?registered=1')
    } catch (err: any) {
      setError(err.message)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="mx-auto max-w-md px-6 py-12">
      <h1 className="text-2xl font-bold text-white">Create your account</h1>
      <p className="mt-1 text-sm text-yellow-500">
        Get <b>$5.00</b> instantly. Valid for 7 days — withdraw before expiry.
      </p>

      <form onSubmit={onSubmit} className="mt-6 space-y-4">
        <input
          className="w-full rounded bg-zinc-900 p-3 text-white border border-zinc-800"
          type="email"
          placeholder="Email"
          value={form.email}
          onChange={(e) => setForm({ ...form, email: e.target.value })}
          required
        />
        <input
          className="w-full rounded bg-zinc-900 p-3 text-white border border-zinc-800"
          type="text"
          placeholder="Username"
          value={form.username}
          onChange={(e) => setForm({ ...form, username: e.target.value })}
          required
        />
        <input
          className="w-full rounded bg-zinc-900 p-3 text-white border border-zinc-800"
          type="password"
          placeholder="Password (8+ chars)"
          value={form.password}
          onChange={(e) => setForm({ ...form, password: e.target.value })}
          required
        />
        <input
          className="w-full rounded bg-zinc-900 p-3 text-white border border-zinc-800"
          type="text"
          placeholder="Referral code (optional)"
          value={form.referralCode}
          onChange={(e) => setForm({ ...form, referralCode: e.target.value })}
        />
        <label className="flex items-start gap-2 text-sm text-zinc-400">
          <input
            type="checkbox"
            checked={form.acceptedTerms}
            onChange={(e) => setForm({ ...form, acceptedTerms: e.target.checked })}
            required
          />
          I agree to the Terms & Privacy Policy.
        </label>

        {error && <p className="text-sm text-red-500">{error}</p>}

        <button
          disabled={loading}
          className="w-full rounded bg-yellow-500 py-3 font-semibold text-black disabled:opacity-50"
        >
          {loading ? 'Creating account…' : 'Sign up & get $5'}
        </button>
      </form>
    </div>
  )
}import bcrypt from 'bcrypt'
import { PrismaClient } from '@prisma/client'
import type { NextAuthOptions } from 'next-auth'
import CredentialsProvider from 'next-auth/providers/credentials'
import { z } from 'zod'

const prisma = new PrismaClient()

export const authOptions: NextAuthOptions = {
  session: { strategy: 'jwt', maxAge: 7 * 24 * 60 * 60 }, // 7 days
  pages: { signIn: '/login' },
  providers: [
    CredentialsProvider({
      name: 'credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        const parsed = z
          .object({ email: z.string().email(), password: z.string().min(8) })
          .safeParse(credentials)
        if (!parsed.success) return null

        const user = await prisma.user.findUnique({
          where: { email: parsed.data.email.toLowerCase() },
        })
        if (!user) return null
        if (!user.emailVerified) throw new Error('EMAIL_NOT_VERIFIED')

        const ok = await bcrypt.compare(parsed.data.password, user.passwordHash)
        if (!ok) return null

        return {
          id: user.id,
          email: user.email,
          name: user.username,
          role: user.role,
        }
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.id = (user as any).id
        token.role = (user as any).role
      }
      return token
    },
    async session({ session, token }) {
      if (session.user) {
        ;(session.user as any).id = token.id
        ;(session.user as any).role = token.role
      }
      return session
    },
  },
  secret: process.env.NEXTAUTH_SECRET,
}import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

async function main() {
  const result = await prisma.user.updateMany({
    where: {
      accountExpiresAt: { lt: new Date() },
      balanceUsd: { gt: 0 }, // mark remaining balances as expired (customize)
    },
    data: {
      // Option A: freeze — do nothing here, middleware blocks access.
      // Option B: zero out — uncomment below to strip expired unwithdrawn balance.
      // balanceUsd: 0,
    },
  })
  console.log(`[expire-accounts] processed ${result.count} accounts`)
}

main().finally(() => prisma.$disconnect())import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { getToken } from 'next-auth/jwt'
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export async function middleware(req: NextRequest) {
  const token = await getToken({ req, secret: process.env.NEXTAUTH_SECRET })
  const { pathname } = req.nextUrl

  // Public routes
  if (
    pathname.startsWith('/login') ||
    pathname.startsWith('/register') ||
    pathname.startsWith('/api/auth') ||
    pathname.startsWith('/api/webhooks')
  ) {
    return NextResponse.next()
  }

  if (!token?.id) return NextResponse.redirect(new URL('/login', req.url))

  const user = await prisma.user.findUnique({
    where: { id: token.id as string },
    select: { accountExpiresAt: true },
  })
  if (user && user.accountExpiresAt < new Date()) {
    return NextResponse.redirect(new URL('/account-expired', req.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!_next|favicon.ico|api/auth|api/webhooks).*)'],
}