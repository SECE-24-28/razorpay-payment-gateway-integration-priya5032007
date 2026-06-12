# TODO

## Phase 1: Fix backend wiring
- [ ] Ensure GraphQL route loads dotenv so KEY_ID/KEY_SECRET are present.

## Phase 2: Frontend auth + catalog + cart
- [ ] Replace `app/page.tsx` with UI for: Sign up, Login, Logout.
- [ ] Implement product search/sort/filter using GraphQL `products` query.
- [ ] Implement add-to-cart and cart display using GraphQL `addToCart` + `cart` query.
- [ ] Implement quantity update + remove/clear using GraphQL mutations.

## Phase 3: Razorpay integration
- [ ] Implement checkout button that calls GraphQL `createOrder` mutation.
- [ ] Load Razorpay Checkout using returned order details.
- [ ] On payment handler, call GraphQL `verifyOrderPayment` mutation.
- [ ] Show success/failure and refresh cart/orders.

## Phase 4: AI chat bot
- [ ] Add minimal `/api/chat` route.
- [ ] Add chat UI to `app/page.tsx`.

## Phase 5: Testing
- [ ] Run `npm run lint`.
- [ ] Run `npm run dev` and verify end-to-end flow.

