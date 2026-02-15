# Design Document: BHRAMAN - AI-Powered Cultural Tourism Platform

## Overview

BHRAMAN is a comprehensive digital ecosystem that bridges the gap between India's rich cultural heritage and modern tourism through AI-powered personalization, blockchain authentication, and sustainable travel practices. The platform serves as a unified marketplace connecting tourists with local guides, artisans, cultural performers, and homestay providers while promoting responsible tourism and community empowerment.

The system architecture follows a microservices approach with Firebase as the backend infrastructure, React.js for the frontend, and AI/ML capabilities powered by Gemini API and Llama 3.2. The platform integrates multiple third-party services including payment gateways, mapping services, video streaming, and blockchain networks to deliver a seamless end-to-end tourism experience.

Key design principles:
- **Mobile-first responsive design** for accessibility across devices
- **AI-driven personalization** for tailored user experiences
- **Scalable cloud architecture** to handle variable traffic loads
- **Security-first approach** for payment and data protection
- **Modular component design** for maintainability and extensibility
- **Real-time communication** for bookings and notifications
- **Blockchain integration** for authenticity verification
- **Sustainability tracking** for responsible tourism

## Architecture

### High-Level System Architecture

The BHRAMAN platform follows a three-tier architecture with clear separation between presentation, business logic, and data layers:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Presentation Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Web App    │  │  Mobile Web  │  │  Admin Panel │         │
│  │  (React.js)  │  │  (React.js)  │  │  (React.js)  │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                          │
│              (Firebase Cloud Functions + REST API)              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Business Logic Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ AI/ML Engine │  │   Booking    │  │   Payment    │         │
│  │ (Gemini API) │  │   Service    │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ Notification │  │   Search     │  │  Blockchain  │         │
│  │   Service    │  │   Service    │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Firebase   │  │   Firebase   │  │     IPFS     │         │
│  │   Realtime   │  │   Storage    │  │  (NFT Data)  │         │
│  │   Database   │  │  (Media)     │  │              │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   External Integrations                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Razorpay   │  │  Google Maps │  │    Twilio    │         │
│  │   (Payment)  │  │     API      │  │    (SMS)     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐  ┌──────────────┐                           │
│  │  Ethereum/   │  │    WebRTC    │                           │
│  │   Polygon    │  │  (Video)     │                           │
│  └──────────────┘  └──────────────┘                           │
└─────────────────────────────────────────────────────────────────┘
```

### Component Architecture

The platform is organized into the following major components:


**1. User Management Component**
- Authentication and authorization
- User profile management
- Role-based access control (Tourist, Guide, Artisan, Performer, Homestay Provider, Admin)
- Session management
- Password recovery

**2. Heritage Discovery Component**
- Heritage site catalog with rich media
- Search and filtering engine
- Content management system
- Multi-language content delivery
- Related content recommendations

**3. AI Recommendation Engine**
- Itinerary generation using Gemini API
- Guide matching algorithm
- Personalized content recommendations
- Interest profiling and learning
- Budget optimization

**4. Booking Management Component**
- Availability management
- Booking creation and confirmation
- Cancellation and refund processing
- Booking history and tracking
- Calendar integration

**5. Payment Processing Component**
- Razorpay integration
- Multiple payment method support
- Escrow management
- Refund processing
- Transaction history and receipts

**6. Marketplace Component**
- Product listing management
- Shopping cart and checkout
- Order fulfillment tracking
- Inventory management
- Product search and filtering

**7. Virtual Experience Component**
- WebRTC video streaming
- VR content delivery
- Workshop scheduling
- Live performance streaming
- Recording and replay

**8. Reward and Gamification Component**
- Points calculation and tracking
- Badge and achievement system
- Leaderboard management
- Referral tracking
- Reward redemption

**9. Blockchain Integration Component**
- NFT minting for artisan products
- Smart contract interaction
- Wallet integration
- IPFS storage for metadata
- Transaction verification

**10. Notification Component**
- Push notification delivery
- Email notification service
- SMS notification via Twilio
- In-app notification center
- Notification preference management

**11. Analytics and Reporting Component**
- User behavior tracking
- Business intelligence dashboards
- Revenue reporting
- Performance monitoring
- Custom report generation

**12. Carbon Footprint Calculator**
- Transportation emission calculation
- Itinerary environmental impact
- Eco-friendly alternative suggestions
- Carbon offset integration
- Sustainability reporting

## Components and Interfaces

### User Management Service

**Responsibilities:**
- Handle user registration, authentication, and authorization
- Manage user profiles and preferences
- Implement role-based access control
- Handle password recovery and account security

**Key Interfaces:**

```typescript
interface UserManagementService {
  registerUser(userData: UserRegistrationData): Promise<UserProfile>
  authenticateUser(credentials: LoginCredentials): Promise<AuthToken>
  getUserProfile(userId: string): Promise<UserProfile>
  updateUserProfile(userId: string, updates: ProfileUpdates): Promise<UserProfile>
  resetPassword(email: string): Promise<void>
  verifyEmail(token: string): Promise<boolean>
  deleteUserAccount(userId: string): Promise<void>
}

interface UserRegistrationData {
  email: string
  password: string
  fullName: string
  phoneNumber: string
  userType: UserType
  preferredLanguage: string
}

interface UserProfile {
  userId: string
  email: string
  fullName: string
  phoneNumber: string
  userType: UserType
  preferences: UserPreferences
  rewardPoints: number
  carbonFootprint: number
  createdAt: Date
  lastLogin: Date
}

enum UserType {
  TOURIST = "tourist",
  LOCAL_GUIDE = "local_guide",
  ARTISAN = "artisan",
  CULTURAL_PERFORMER = "cultural_performer",
  HOMESTAY_PROVIDER = "homestay_provider",
  ADMIN = "admin"
}
```

### AI Recommendation Engine

**Responsibilities:**
- Generate personalized itineraries based on user preferences
- Match tourists with appropriate local guides
- Recommend heritage sites and cultural experiences
- Optimize travel routes and budgets
- Learn from user behavior and feedback

**Key Interfaces:**

```typescript
interface AIRecommendationEngine {
  generateItinerary(request: ItineraryRequest): Promise<Itinerary>
  matchGuides(criteria: GuideMatchCriteria): Promise<LocalGuide[]>
  recommendHeritageSites(userId: string, context: RecommendationContext): Promise<HeritageSite[]>
  recommendExperiences(userId: string, location: Location): Promise<CulturalExperience[]>
  optimizeRoute(itinerary: Itinerary): Promise<OptimizedItinerary>
}

interface ItineraryRequest {
  userId: string
  startLocation: Location
  duration: number // in days
  budget: BudgetRange
  interests: string[]
  travelStyle: TravelStyle
  groupSize: number
  startDate: Date
}

interface Itinerary {
  itineraryId: string
  userId: string
  destinations: Destination[]
  accommodations: Accommodation[]
  experiences: CulturalExperience[]
  guides: LocalGuide[]
  transportation: TransportationPlan[]
  totalCost: number
  carbonFootprint: number
  duration: number
  createdAt: Date
}

interface GuideMatchCriteria {
  location: Location
  languages: string[]
  specializations: string[]
  dateRange: DateRange
  budget: number
  minRating: number
}
```

### Booking Management Service

**Responsibilities:**
- Handle booking creation and confirmation
- Manage availability for guides and accommodations
- Process cancellations and refunds
- Track booking status and history
- Send booking notifications

**Key Interfaces:**

```typescript
interface BookingManagementService {
  createBooking(bookingData: BookingRequest): Promise<Booking>
  confirmBooking(bookingId: string): Promise<Booking>
  cancelBooking(bookingId: string, reason: string): Promise<CancellationResult>
  getBookingDetails(bookingId: string): Promise<Booking>
  getUserBookings(userId: string, filters: BookingFilters): Promise<Booking[]>
  checkAvailability(resourceId: string, dateRange: DateRange): Promise<AvailabilityStatus>
  updateBookingStatus(bookingId: string, status: BookingStatus): Promise<Booking>
}

interface BookingRequest {
  userId: string
  resourceType: ResourceType
  resourceId: string
  dateRange: DateRange
  participants: number
  specialRequests: string
  paymentMethod: PaymentMethod
}

interface Booking {
  bookingId: string
  userId: string
  resourceType: ResourceType
  resourceId: string
  dateRange: DateRange
  status: BookingStatus
  totalAmount: number
  paymentStatus: PaymentStatus
  confirmationCode: string
  createdAt: Date
  updatedAt: Date
}

enum BookingStatus {
  PENDING = "pending",
  CONFIRMED = "confirmed",
  CANCELLED = "cancelled",
  COMPLETED = "completed",
  REFUNDED = "refunded"
}

enum ResourceType {
  GUIDE = "guide",
  ACCOMMODATION = "accommodation",
  EXPERIENCE = "experience",
  VIRTUAL_EXPERIENCE = "virtual_experience",
  FOOD_TOUR = "food_tour"
}
```

### Payment Processing Service

**Responsibilities:**
- Process payments through Razorpay gateway
- Handle multiple payment methods
- Manage escrow for service bookings
- Process refunds and cancellations
- Generate receipts and transaction records

**Key Interfaces:**

```typescript
interface PaymentProcessingService {
  initiatePayment(paymentRequest: PaymentRequest): Promise<PaymentSession>
  processPayment(sessionId: string, paymentDetails: PaymentDetails): Promise<PaymentResult>
  processRefund(transactionId: string, amount: number, reason: string): Promise<RefundResult>
  getTransactionHistory(userId: string, filters: TransactionFilters): Promise<Transaction[]>
  releaseEscrow(bookingId: string): Promise<void>
  generateReceipt(transactionId: string): Promise<Receipt>
}

interface PaymentRequest {
  userId: string
  bookingId: string
  amount: number
  currency: string
  paymentMethod: PaymentMethod
  description: string
}

interface PaymentResult {
  transactionId: string
  status: PaymentStatus
  amount: number
  paymentMethod: PaymentMethod
  timestamp: Date
  receiptUrl: string
}

enum PaymentStatus {
  PENDING = "pending",
  SUCCESS = "success",
  FAILED = "failed",
  REFUNDED = "refunded",
  IN_ESCROW = "in_escrow"
}

enum PaymentMethod {
  CREDIT_CARD = "credit_card",
  DEBIT_CARD = "debit_card",
  UPI = "upi",
  NET_BANKING = "net_banking",
  WALLET = "wallet"
}
```

### Marketplace Service

**Responsibilities:**
- Manage artisan product listings
- Handle shopping cart and checkout
- Process orders and track fulfillment
- Generate NFT certificates for products
- Manage inventory and pricing

**Key Interfaces:**

```typescript
interface MarketplaceService {
  listProduct(productData: ProductListing): Promise<Product>
  updateProduct(productId: string, updates: ProductUpdates): Promise<Product>
  searchProducts(query: SearchQuery, filters: ProductFilters): Promise<Product[]>
  addToCart(userId: string, productId: string, quantity: number): Promise<Cart>
  checkout(userId: string, shippingAddress: Address): Promise<Order>
  trackOrder(orderId: string): Promise<OrderStatus>
  generateNFTCertificate(productId: string, buyerId: string): Promise<NFTCertificate>
}

interface Product {
  productId: string
  artisanId: string
  name: string
  description: string
  category: string
  price: number
  images: string[]
  inventory: number
  craftType: string
  region: string
  hasNFT: boolean
  rating: number
  createdAt: Date
}

interface Order {
  orderId: string
  userId: string
  items: OrderItem[]
  totalAmount: number
  shippingAddress: Address
  orderStatus: OrderStatus
  paymentStatus: PaymentStatus
  trackingNumber: string
  createdAt: Date
  estimatedDelivery: Date
}
```

### Blockchain Integration Service

**Responsibilities:**
- Mint NFT certificates for artisan products
- Interact with Ethereum/Polygon smart contracts
- Store metadata on IPFS
- Manage wallet connections
- Verify NFT authenticity

**Key Interfaces:**

```typescript
interface BlockchainService {
  mintNFT(metadata: NFTMetadata): Promise<NFTCertificate>
  transferNFT(nftId: string, fromAddress: string, toAddress: string): Promise<TransferResult>
  verifyNFT(nftId: string): Promise<NFTVerification>
  uploadToIPFS(data: any): Promise<string> // returns IPFS hash
  connectWallet(walletAddress: string): Promise<WalletConnection>
  getNFTsByOwner(ownerAddress: string): Promise<NFTCertificate[]>
}

interface NFTMetadata {
  productId: string
  productName: string
  artisanName: string
  artisanId: string
  craftType: string
  region: string
  creationDate: Date
  images: string[]
  description: string
  authenticityCertificate: string
}

interface NFTCertificate {
  nftId: string
  tokenId: string
  contractAddress: string
  ownerAddress: string
  metadata: NFTMetadata
  ipfsHash: string
  mintedAt: Date
  blockchain: "ethereum" | "polygon"
}
```

## Data Models

### Core Data Structures

**User Profile Schema:**

```typescript
interface UserProfile {
  userId: string // Primary key
  email: string // Unique, indexed
  passwordHash: string
  fullName: string
  phoneNumber: string
  userType: UserType
  profileImage: string
  preferences: {
    language: string
    currency: string
    interests: string[]
    dietaryRestrictions: string[]
    travelStyle: TravelStyle
    notificationSettings: NotificationPreferences
  }
  rewardPoints: number
  carbonFootprint: number
  badges: Badge[]
  verificationStatus: {
    emailVerified: boolean
    phoneVerified: boolean
    identityVerified: boolean
  }
  createdAt: Date
  lastLogin: Date
  isActive: boolean
}
```

**Heritage Site Schema:**

```typescript
interface HeritageSite {
  siteId: string // Primary key
  name: string
  description: string
  location: {
    address: string
    city: string
    state: string
    country: string
    coordinates: {
      latitude: number
      longitude: number
    }
  }
  category: string // temple, fort, monument, museum, etc.
  unescoStatus: boolean
  images: string[]
  videos: string[]
  virtualTourUrl: string
  historicalFacts: string[]
  visitingHours: {
    openTime: string
    closeTime: string
    closedDays: string[]
  }
  ticketPricing: {
    indian: number
    foreign: number
    student: number
  }
  amenities: string[]
  accessibility: string[]
  languages: string[] // Available content languages
  rating: number
  reviewCount: number
  popularityScore: number
  createdAt: Date
  updatedAt: Date
}
```

**Local Guide Schema:**

```typescript
interface LocalGuide {
  guideId: string // Primary key
  userId: string // Foreign key to UserProfile
  certifications: Certification[]
  specializations: string[]
  languages: string[]
  experienceYears: number
  coverageAreas: string[] // Cities/regions
  pricing: {
    hourlyRate: number
    halfDayRate: number
    fullDayRate: number
  }
  availability: AvailabilitySlot[]
  rating: number
  reviewCount: number
  totalBookings: number
  bio: string
  photos: string[]
  verificationStatus: VerificationStatus
  createdAt: Date
  isActive: boolean
}

interface Certification {
  certificationId: string
  name: string
  issuingAuthority: string
  issueDate: Date
  expiryDate: Date
  documentUrl: string
  verified: boolean
}
```

**Booking Schema:**

```typescript
interface Booking {
  bookingId: string // Primary key
  userId: string // Foreign key
  resourceType: ResourceType
  resourceId: string // Guide, accommodation, or experience ID
  dateRange: {
    startDate: Date
    endDate: Date
  }
  participants: number
  status: BookingStatus
  paymentDetails: {
    amount: number
    currency: string
    paymentMethod: PaymentMethod
    transactionId: string
    paymentStatus: PaymentStatus
    escrowReleased: boolean
  }
  confirmationCode: string
  specialRequests: string
  cancellationPolicy: string
  cancellationReason: string
  review: {
    rating: number
    comment: string
    reviewDate: Date
  }
  createdAt: Date
  updatedAt: Date
}
```

**Itinerary Schema:**

```typescript
interface Itinerary {
  itineraryId: string // Primary key
  userId: string // Foreign key
  name: string
  description: string
  duration: number // days
  startDate: Date
  endDate: Date
  destinations: ItineraryDestination[]
  totalCost: number
  carbonFootprint: number
  status: "draft" | "confirmed" | "completed"
  isPublic: boolean
  likes: number
  createdAt: Date
  updatedAt: Date
}

interface ItineraryDestination {
  day: number
  heritageSites: string[] // Site IDs
  experiences: string[] // Experience IDs
  accommodation: string // Accommodation ID
  guide: string // Guide ID
  meals: string[] // Food experience IDs
  transportation: {
    mode: string
    from: string
    to: string
    duration: number
    cost: number
    carbonEmission: number
  }
  notes: string
}
```

**Product Schema (Marketplace):**

```typescript
interface Product {
  productId: string // Primary key
  artisanId: string // Foreign key to UserProfile
  name: string
  description: string
  category: string
  craftType: string
  region: string
  price: number
  currency: string
  images: string[]
  inventory: number
  dimensions: {
    length: number
    width: number
    height: number
    weight: number
  }
  materials: string[]
  hasNFT: boolean
  nftId: string
  rating: number
  reviewCount: number
  tags: string[]
  isActive: boolean
  createdAt: Date
  updatedAt: Date
}
```

**Reward Points Transaction Schema:**

```typescript
interface RewardTransaction {
  transactionId: string // Primary key
  userId: string // Foreign key
  points: number // Positive for earning, negative for redemption
  type: RewardType
  description: string
  referenceId: string // Booking ID, order ID, etc.
  createdAt: Date
}

enum RewardType {
  BOOKING_COMPLETED = "booking_completed",
  REVIEW_SUBMITTED = "review_submitted",
  REFERRAL = "referral",
  ECO_FRIENDLY_CHOICE = "eco_friendly_choice",
  SOCIAL_SHARE = "social_share",
  REDEMPTION = "redemption",
  BADGE_EARNED = "badge_earned"
}
```

### Database Schema Design

Firebase Realtime Database structure:

```
/users
  /{userId}
    - profile data
    - preferences
    - reward points
    
/heritage-sites
  /{siteId}
    - site information
    - media URLs
    - ratings
    
/guides
  /{guideId}
    - guide profile
    - certifications
    - availability
    
/bookings
  /{bookingId}
    - booking details
    - payment info
    - status
    
/itineraries
  /{itineraryId}
    - itinerary data
    - destinations
    - bookings
    
/products
  /{productId}
    - product details
    - inventory
    - NFT info
    
/orders
  /{orderId}
    - order details
    - items
    - shipping
    
/reviews
  /{resourceType}
    /{resourceId}
      /{reviewId}
        - rating
        - comment
        - user
        
/notifications
  /{userId}
    /{notificationId}
      - message
      - type
      - read status
      
/reward-transactions
  /{userId}
    /{transactionId}
      - points
      - type
      - reference
```

### Data Indexing Strategy

Key indexes for performance optimization:

1. **Users**: email, userType, createdAt
2. **Heritage Sites**: location.state, category, unescoStatus, popularityScore
3. **Guides**: coverageAreas, languages, rating, availability
4. **Bookings**: userId, resourceId, status, dateRange.startDate
5. **Products**: artisanId, category, region, rating
6. **Itineraries**: userId, status, startDate

