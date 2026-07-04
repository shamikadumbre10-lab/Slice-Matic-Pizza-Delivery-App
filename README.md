# 🍕 SliceMatic — PizzaFlow Ordering System
### FDE Academy Programme · Batch 2487 · Stage 2 Submission

> A fully functional, cart-based pizza ordering system built as a Gradio MVP.  
> From customer intake to itemised GST bill — with validation, discounts, and order logging.

---

## 📌 What This Is

SliceMatic is a digital ordering system for a single-outlet pizza delivery brand in New Ashok Nagar, Delhi. This Stage 2 submission is the **Gradio MVP** — a working web application that replaces the outlet's phone-based order-taking with a structured, validated, data-logging ordering flow.

The system handles:
- Customer intake (name + phone validation)
- A multi-pizza cart (each pizza gets its own base, quantity, and toppings)
- Automatic 10% discount at 5+ pizzas
- GST @ 18% on the post-discount total
- Three payment modes (Cash / Card / UPI)
- Persistent order logging to `orders_log.txt`

---

## 🗂️ File Structure

```
Slice-Matic-Pizza-Delivery-App/
│
├── app.py                    # Gradio UI — step-by-step ordering flow
├── pizzaflow_core.py         # All business logic (validation, pricing, persistence)
├── test_core.py              # 65 unit tests covering all 8 required edge cases
├── generate_sample_log.py    # Generates a sample orders_log.txt for submission
│
├── Types_of_Base.txt         # Menu: bases/crusts (ID;Name;Price)
├── Types_of_Pizza.txt        # Menu: pizzas (ID;Name;Price)
├── Types_of_Toppings.txt     # Menu: toppings (ID;Name;Price)
│
├── orders_log.txt            # Sample order log (auto-generated)
└── README.md                 # This file
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│              app.py (Gradio UI)         │
│  Step 1: Name + Phone                   │
│  Step 2: Pizza cards (base/qty/toppings)│
│  Step 3: Bill (gr.Dataframe)            │
│  Step 4: Payment mode                   │
│  Step 5: Confirmation                   │
└────────────────┬────────────────────────┘
                 │ calls
┌────────────────▼────────────────────────┐
│         pizzaflow_core.py               │
│  validate_name()                        │
│  validate_phone()                       │
│  validate_line_quantity()               │
│  validate_topping_quantity()            │
│  validate_order_total()                 │
│  compute_cart_bill()                    │
│  append_order()                         │
└────────────────┬────────────────────────┘
                 │ reads
┌────────────────▼────────────────────────┐
│  Types_of_Base.txt                      │
│  Types_of_Pizza.txt      (menu files)   │
│  Types_of_Toppings.txt                  │
│  orders_log.txt          (order log)    │
└─────────────────────────────────────────┘
```

**Key design decision:** All business rules live exclusively in `pizzaflow_core.py`. `app.py` contains zero business logic — it only wires Gradio UI events to core functions. This means the grader can swap menu `.txt` files without touching the UI, and every rule is independently testable with no browser involved.

---

## ⚙️ Setup & Running

### Prerequisites
- Python 3.9 or higher
- pip

### Option A — Run locally

```bash
# 1. Clone the repo
git clone https://github.com/shamikadumbre10-lab/Slice-Matic-Pizza-Delivery-App.git
cd Slice-Matic-Pizza-Delivery-App

# 2. Install Gradio
pip install gradio

# 3. Run the test suite first (should show 65 passed, 0 failed)
python3 test_core.py

# 4. Launch the app
python3 app.py
```

Open `http://127.0.0.1:7860` in your browser.

### Option B — Run in Google Colab

```python
# Cell 1: Install, test, and launch (run after uploading all 7 files)
!pip install gradio -q

!python3 test_core.py

import importlib
import app
importlib.reload(app)
app.demo.launch(share=True)
```

Click the `https://xxxxx.gradio.live` link that appears — this is your public shareable URL.

---

## 🧪 Test Suite

Run with:
```bash
python3 test_core.py
```

**65 tests** covering:

| Edge Case | What's Tested |
|-----------|--------------|
| EC-1 | Name with only spaces rejected |
| EC-2 | Phone with 10 digits but starting with 1 rejected |
| EC-3 | Line quantity = 11 rejected; order total = 0 rejected |
| EC-4 | Out-of-range menu selection (now via dropdown — structurally prevented) |
| EC-5 | Price typed instead of list number (now via dropdown — structurally prevented) |
| EC-6 | Empty input at every prompt |
| EC-7 | Non-integer quantity ("three", "2.5") rejected |
| EC-8 | Menu file with a missing price field — file still loads, bad line skipped |
| — | Pricing math: unit price, subtotal, discount, GST, final total |
| — | Discount boundary: exactly 5 pizzas triggers 10% |
| — | Multi-topping per pizza: each topping has its own quantity |
| — | Order persistence: append + read-back, two orders don't overwrite each other |

---

## 🍕 Ordering Flow

```
[ Step 1 ] Enter name + phone
       ↓
[ Step 2 ] Build your cart
           — One card per pizza (loaded from Types_of_Pizza.txt)
           — Each pizza: choose base, set quantity (0 = skip)
           — Each pizza: expand Toppings panel, set qty per topping (0 = none)
       ↓
[ Step 3 ] Review itemised bill
           — Base + pizza + toppings broken out per line
           — Discount shown if qty ≥ 5
           — GST @ 18% on post-discount total
           — Final payable clearly marked
       ↓
[ Step 4 ] Choose payment (1=Cash, 2=Card, 3=UPI)
       ↓
[ Step 5 ] Confirmation + order saved to orders_log.txt
```

---

## 💰 Business Rules (from PRD Stage 1)

| Rule | Value |
|------|-------|
| Max pizzas per single pizza type | 10 |
| Max pizzas per order (total) | 10 |
| Discount threshold | ≥ 5 pizzas |
| Discount rate | 10% |
| GST rate | 18% |
| GST applied on | Post-discount subtotal |
| Max toppings quantity per topping | 5x |
| Payment modes | Cash, Card, UPI |

---

## 📋 Order Log Format

Every completed order is appended to `orders_log.txt` as one pipe-separated line, with a blank line between orders:

```
timestamp|customer_name|phone|items|subtotal|discount|gst|final_total|payment_mode
```

The `items` field is a nested format — one pizza line per `;`, sub-fields separated by `:`, toppings as `T2x2+T5x1` (topping ID × quantity).

Example:
```
2026-06-27T13:40:02|Shamika Sharma|9876543210|P7:BBQ Chicken:B3:Cheese Burst:229.00:379.00:3:T2x2+T5x1:2355.00;P1:Margherita:B1:Thin Crust:149.00:299.00:2:T2x1:1034.00|3389.00|338.90|549.02|3599.12|UPI
```

---

## 🖼️ Pizza Images

The app hotlinks pizza photos from **Wikimedia Commons** (freely licensed, no API key required). Five of the eight pizzas have a specific matching photo; the remaining three (Greek Mediterranean, Farm House, Paneer Tikka) use a high-quality generic pizza fallback. If the app is run offline, images won't load but the ordering flow works identically.

---

## 📁 Menu File Format

All three menu files follow `ID;Name;Price(INR)` per line:

```
B1;Thin Crust;149
B2;Thick Crust;179
...
```

The loader handles malformed lines defensively — a single bad line is skipped with a warning rather than crashing the app. The grader can swap these files before evaluation; the app will load whatever valid items the replacement files contain.

---

## 👩‍💻 Author

**Shamika** · Decision Science Manager · FDE Academy Programme Batch 2487  
GitHub: [shamikadumbre10-lab](https://github.com/shamikadumbre10-lab)

---

## 🔜 Stage 3 (Coming Next)

Stage 3 will rebuild this as a full-stack production application:
- **Frontend:** Next.js deployed on Vercel
- **Backend + Database:** Supabase (PostgreSQL)
- **AI Feature:** OpenRouter-powered recommendation engine
- **Admin Dashboard:** Order history, revenue summary, CSV export
