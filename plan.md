# Implementation Plan - Emma Ken Wallet

Replicating the provided Flutter Mobile Money application in React.

## User Requirements
- Login with phone number.
- Dashboard showing balance (UGX 250,000).
- Send Money screen with 2% fee calculation.
- Mock API interaction for transaction submission.
- Mobile-responsive UI.

## Proposed Architecture
- **Framework**: React + Vite + TypeScript
- **Routing**: React Router DOM
- **State Management**: React Context API (with localStorage for persistence)
- **Styling**: Tailwind CSS + Lucide Icons + Shadcn UI
- **Components**: Mobile-first layout, custom cards, and forms.

## File Touch List
- `src/App.tsx`: Main router configuration.
- `src/context/WalletContext.tsx`: Manages balance and user session.
- `src/components/layout/MobileContainer.tsx`: Provides a mobile app frame.
- `src/screens/LoginScreen.tsx`: Phone number input and navigation.
- `src/screens/DashboardScreen.tsx`: Balance display and navigation.
- `src/screens/SendMoneyScreen.tsx`: Transfer form with fee calculation.
- `src/services/apiService.ts`: Simulated backend service.

## Phased Implementation

### Phase 1: Foundation (Context & Routing)
- Set up `WalletContext` to handle balance (initially 250,000 UGX) and user phone number.
- Implement basic routing using `react-router-dom`.
- Create a `MobileContainer` component to center the app and give it a mobile look.

### Phase 2: Login & Dashboard Screens
- Build `LoginScreen` with a phone number field.
- Build `DashboardScreen` showing the balance from context.
- Ensure navigation between screens works as expected.

### Phase 3: Send Money Logic & UI
- Build `SendMoneyScreen`.
- Implement real-time fee calculation (2% of amount).
- Create `apiService.ts` to simulate the POST request.
- Update balance in context upon successful transfer.

### Phase 4: Styling & Final Polish
- Apply green primary theme as per Flutter code (`primarySwatch: Colors.green`).
- Use Lucide icons for a modern look.
- Add success/error notifications (Toasts).
- Final verification of all flows.

## Risks & Considerations
- **Mock Persistence**: Since there is no real backend, balance will reset on clear of localStorage.
- **Form Validation**: Simple validation for phone numbers and numeric amounts.