import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt

# ==========================================================
# PAGE CONFIGURATION
# ==========================================================

st.set_page_config(
    page_title="Pawfectly Made by Licious | Subscription Sales Calculator",
    page_icon="🥩",
    layout="wide"
)

st.title("🥩 Pawfectly Made by Licious")
st.subheader("Subscription Sales Calculator")

st.caption("Internal Sales Tool")

st.divider()

# ==========================================================
# PLAN MASTER
# ==========================================================

PLAN_MASTER = {

    "Weekly": {
        "weeks": 1,
        "total_packs": 7,
        "split_delivery": 50,
        "divided_packaging": 150
    },

    "Monthly": {
        "weeks": 4,
        "total_packs": 28,
        "split_delivery": 200,
        "divided_packaging": 600
    },

    "Quarterly": {
        "weeks": 12,
        "total_packs": 84,
        "split_delivery": 600,
        "divided_packaging": 1800
    },

    "Half-Yearly": {
        "weeks": 24,
        "total_packs": 168,
        "split_delivery": 1200,
        "divided_packaging": 3600
    }

}

# ==========================================================
# MEAT MASTER
# ==========================================================

MEAT_MASTER = pd.DataFrame({

    "Meat Type":[
        "Chicken",
        "Lamb",
        "Egg",
        "Fish"
    ],

    "Price / Kg":[
        460,
        650,
        350,
        480
    ]

})

# ==========================================================
# SUBSCRIPTION DETAILS
# ==========================================================

st.header("📦 Subscription Details")

left, right = st.columns(2)

with left:

    selected_plan = st.selectbox(
        "Select Subscription Plan",
        list(PLAN_MASTER.keys())
    )

weeks = PLAN_MASTER[selected_plan]["weeks"]

total_packs = PLAN_MASTER[selected_plan]["total_packs"]

with right:

    st.metric(
        "Subscription Packs",
        total_packs
    )

st.divider()

# ==========================================================
# PACK CONFIGURATION
# ==========================================================

st.header("📦 Pack Configuration")

pack_size = st.number_input(

    "Pack Size (grams)",

    min_value=1,

    value=350,

    step=1,

    help="This quantity will be used for every pack throughout the subscription."

)

st.info(
    f"""
✅ Customer has selected **{pack_size} g per pack**.

This pack size will remain the same for every Chicken, Lamb, Egg and Fish pack throughout the subscription.
"""
)

st.divider()

# ==========================================================
# OPTIONAL SERVICES
# ==========================================================

st.header("🚚 Optional Services")

left, right = st.columns(2)

with left:

    split_delivery = st.checkbox(
        "Split Delivery"
    )

with right:

    divided_packaging = st.checkbox(
        "Divided Packaging"
    )

st.divider()

# ==========================================================
# WEEKLY MEAT DISTRIBUTION
# ==========================================================

st.header("🥩 Weekly Meat Distribution")

st.write(
    "Enter how many packs of each meat type the customer wants every week. "
    "The total must always be 7 packs."
)

# ----------------------------------------------------------
# Weekly Menu Table
# ----------------------------------------------------------

weekly_df = MEAT_MASTER.copy()

weekly_df["Packs / Week"] = [0, 0, 0, 0]

weekly_df = st.data_editor(

    weekly_df,

    hide_index=True,

    use_container_width=True,

    num_rows="fixed",

    column_config={

        "Meat Type": st.column_config.TextColumn(
            disabled=True
        ),

        "Price / Kg": st.column_config.NumberColumn(
            disabled=True,
            format="₹%d"
        ),

        "Packs / Week": st.column_config.NumberColumn(
            min_value=0,
            step=1,
            help="Number of packs delivered each week."
        )

    }

)

# ==========================================================
# WEEKLY PACK VALIDATION
# ==========================================================

weekly_packs = weekly_df["Packs / Week"].sum()

remaining_packs = 7 - weekly_packs

st.divider()

c1, c2, c3 = st.columns(3)

with c1:
    st.metric(
        "Weekly Packs Required",
        7
    )

with c2:
    st.metric(
        "Weekly Packs Selected",
        weekly_packs
    )

with c3:

    if weekly_packs == 7:
        st.success("✅ Weekly Menu Completed")

    elif weekly_packs < 7:
        st.warning(
            f"Add {remaining_packs} More Pack(s)"
        )

    else:
        st.error(
            f"Remove {abs(remaining_packs)} Pack(s)"
        )

# ==========================================================
# SUBSCRIPTION INFORMATION
# ==========================================================

st.divider()

st.subheader("📦 Subscription Summary")

summary_df = pd.DataFrame({

    "Subscription Plan": [selected_plan],
    "Weeks": [weeks],
    "Weekly Packs": [7],
    "Total Packs": [total_packs],
    "Pack Size": [f"{pack_size} g"]

})

st.dataframe(
    summary_df,
    hide_index=True,
    use_container_width=True
)

st.info(
    f"""
The customer will receive **{weekly_packs} packs every week** for **{weeks} week(s)**.

If the weekly menu contains **7 packs**, the total subscription will include **{total_packs} packs**, with each pack weighing **{pack_size} g**.
"""
)
# ==========================================================
# COST CALCULATION
# ==========================================================

st.header("💰 Pricing Summary")

# ----------------------------------------------------------
# Cost Per Pack
# Formula:
# (Price per Kg ÷ 1000) × Pack Size
# ----------------------------------------------------------

weekly_df["Cost / Pack"] = (
    weekly_df["Price / Kg"] / 1000
) * pack_size

# ----------------------------------------------------------
# Weekly Cost
# ----------------------------------------------------------

weekly_df["Weekly Cost"] = (
    weekly_df["Cost / Pack"]
    * weekly_df["Packs / Week"]
)

# ----------------------------------------------------------
# Total Packs for Subscription
# ----------------------------------------------------------

weekly_df["Subscription Packs"] = (
    weekly_df["Packs / Week"]
    * weeks
)

# ----------------------------------------------------------
# Subscription Cost
# ----------------------------------------------------------

weekly_df["Subscription Cost"] = (
    weekly_df["Weekly Cost"]
    * weeks
)

# ==========================================================
# TOTALS
# ==========================================================

weekly_cost = weekly_df["Weekly Cost"].sum()

subscription_cost = weekly_df["Subscription Cost"].sum()

# ==========================================================
# OPTIONAL CHARGES
# ==========================================================

split_delivery_charge = (
    PLAN_MASTER[selected_plan]["split_delivery"]
    if split_delivery else 0
)

packaging_charge = (
    PLAN_MASTER[selected_plan]["divided_packaging"]
    if divided_packaging else 0
)

# ==========================================================
# SUBTOTAL
# ==========================================================

subtotal = (
    subscription_cost
    + split_delivery_charge
    + packaging_charge
)

# ==========================================================
# GST
# ==========================================================

GST_RATE = 0.18

gst_amount = subtotal * GST_RATE

# ==========================================================
# GRAND TOTAL
# ==========================================================

grand_total = subtotal + gst_amount

# ==========================================================
# KPI CARDS
# ==========================================================

st.divider()

k1, k2, k3 = st.columns(3)

with k1:

    st.metric(
        "Weekly Cost",
        f"₹{weekly_cost:,.2f}"
    )

with k2:

    st.metric(
        "Subscription Cost",
        f"₹{subscription_cost:,.2f}"
    )

with k3:

    st.metric(
        "Grand Total",
        f"₹{grand_total:,.2f}"
    )

st.divider()

k4, k5, k6 = st.columns(3)

with k4:

    st.metric(
        "Split Delivery",
        f"₹{split_delivery_charge:,.2f}"
    )

with k5:

    st.metric(
        "Packaging",
        f"₹{packaging_charge:,.2f}"
    )

with k6:

    st.metric(
        "GST (18%)",
        f"₹{gst_amount:,.2f}"
    )

# ==========================================================
# PRODUCT BREAKDOWN
# ==========================================================

st.divider()

st.header("📋 Meat-wise Cost Breakdown")

display_df = weekly_df.copy()

display_df["Price / Kg"] = display_df["Price / Kg"].map(
    lambda x: f"₹{x}"
)

display_df["Cost / Pack"] = display_df["Cost / Pack"].map(
    lambda x: f"₹{x:.2f}"
)

display_df["Weekly Cost"] = display_df["Weekly Cost"].map(
    lambda x: f"₹{x:.2f}"
)

display_df["Subscription Cost"] = display_df["Subscription Cost"].map(
    lambda x: f"₹{x:.2f}"
)

st.dataframe(
    display_df,
    hide_index=True,
    use_container_width=True
)
# ==========================================================
# DELIVERY SCHEDULE
# ==========================================================

st.divider()

st.header("🚚 Delivery Schedule")

if split_delivery:

    if selected_plan == "Weekly":

        delivery_df = pd.DataFrame({
            "Delivery":[
                "Delivery 1",
                "Delivery 2"
            ],
            "Packs":[
                4,
                3
            ]
        })

    else:

        first_delivery = total_packs // 2
        second_delivery = total_packs - first_delivery

        delivery_df = pd.DataFrame({
            "Delivery":[
                "Delivery 1",
                "Delivery 2"
            ],
            "Packs":[
                first_delivery,
                second_delivery
            ]
        })

    st.success("Split Delivery Selected")

    st.dataframe(
        delivery_df,
        hide_index=True,
        use_container_width=True
    )

else:

    st.info(
        f"Customer will receive {total_packs} packs in a single delivery."
    )

# ==========================================================
# INVOICE SUMMARY
# ==========================================================

st.divider()

st.header("🧾 Invoice Summary")

invoice_df = pd.DataFrame({

    "Description":[
        "Subscription Plan",
        "Subscription Weeks",
        "Pack Size",
        "Weekly Packs",
        "Total Subscription Packs",
        "Subscription Cost",
        "Split Delivery",
        "Divided Packaging",
        "Subtotal",
        "GST (18%)",
        "Grand Total"
    ],

    "Value":[
        selected_plan,
        weeks,
        f"{pack_size} g",
        7,
        total_packs,
        f"₹{subscription_cost:,.2f}",
        f"₹{split_delivery_charge:,.2f}",
        f"₹{packaging_charge:,.2f}",
        f"₹{subtotal:,.2f}",
        f"₹{gst_amount:,.2f}",
        f"₹{grand_total:,.2f}"
    ]

})

st.dataframe(
    invoice_df,
    hide_index=True,
    use_container_width=True
)

# ==========================================================
# COST BREAKDOWN CHART
# ==========================================================

st.divider()

st.header("📊 Cost Breakdown")

chart_df = pd.DataFrame({

    "Category":[
        "Subscription",
        "Split Delivery",
        "Packaging",
        "GST"
    ],

    "Amount":[
        subscription_cost,
        split_delivery_charge,
        packaging_charge,
        gst_amount
    ]

})

st.bar_chart(
    chart_df,
    x="Category",
    y="Amount"
)

# ==========================================================
# CUSTOMER QUOTE
# ==========================================================

st.divider()

st.header("💬 Customer Quote")

quote = f"""
PAWFECTLY MADE BY LICIOUS

Subscription Plan : {selected_plan}

Pack Size : {pack_size} g

Subscription Duration : {weeks} Week(s)

Weekly Packs : 7

Total Packs : {total_packs}

--------------------------------------------

Subscription Cost : ₹{subscription_cost:,.2f}

Split Delivery : ₹{split_delivery_charge:,.2f}

Divided Packaging : ₹{packaging_charge:,.2f}

Subtotal : ₹{subtotal:,.2f}

GST (18%) : ₹{gst_amount:,.2f}

--------------------------------------------

GRAND TOTAL

₹{grand_total:,.2f}

Thank you for choosing Pawfectly Made by Licious.
"""

st.text_area(
    "Copy & Share",
    quote,
    height=320
)

# ==========================================================
# VALIDATION
# ==========================================================

st.divider()

if weekly_packs == 7:

    st.success(
        "✅ Weekly menu is complete. Quote is ready to share."
    )

else:

    st.error(
        "❌ Weekly menu must contain exactly 7 packs before generating the quotation."
    )
# ==========================================================
# WEEKLY DELIVERY SCHEDULE
# ==========================================================

st.divider()

st.header("📅 Weekly Delivery Schedule")

schedule = pd.DataFrame({

    "Week":[
        f"Week {i}" for i in range(1, weeks + 1)
    ],

    "Packs Delivered":[
        7 for _ in range(weeks)
    ],

    "Pack Size":[
        f"{pack_size} g" for _ in range(weeks)
    ]

})

st.dataframe(
    schedule,
    hide_index=True,
    use_container_width=True
)

st.success(
    f"""
Customer will receive **7 packs every week**
for **{weeks} week(s)**.

Total Subscription Packs : **{total_packs}**
"""
)

# ==========================================================
# MEAT SWAP CALCULATOR
# ==========================================================

st.divider()

st.header("🔄 Meat Swap Calculator")

st.write(
    "Use this calculator when the customer wants to replace one meat type with another."
)

left, right = st.columns(2)

with left:

    current_meat = st.selectbox(
        "Current Meat",
        MEAT_MASTER["Meat Type"],
        key="current"
    )

with right:

    new_meat = st.selectbox(
        "New Meat",
        MEAT_MASTER["Meat Type"],
        key="new"
    )

packs_to_swap = st.number_input(

    "Number of Packs to Replace",

    min_value=1,

    value=1

)

current_price = MEAT_MASTER.loc[
    MEAT_MASTER["Meat Type"] == current_meat,
    "Price / Kg"
].iloc[0]

new_price = MEAT_MASTER.loc[
    MEAT_MASTER["Meat Type"] == new_meat,
    "Price / Kg"
].iloc[0]

current_cost = (
    current_price / 1000
) * pack_size * packs_to_swap

new_cost = (
    new_price / 1000
) * pack_size * packs_to_swap

difference = new_cost - current_cost

st.divider()

m1, m2, m3 = st.columns(3)

m1.metric(
    "Current Cost",
    f"₹{current_cost:,.2f}"
)

m2.metric(
    "New Cost",
    f"₹{new_cost:,.2f}"
)

if difference >= 0:

    m3.metric(
        "Extra to Pay",
        f"₹{difference:,.2f}"
    )

else:

    m3.metric(
        "Refund",
        f"₹{abs(difference):,.2f}"
    )

st.divider()

if difference > 0:

    st.success(
        f"""
Customer is replacing

**{packs_to_swap} pack(s)**

From **{current_meat}**

To **{new_meat}**

Additional Amount

### ₹{difference:,.2f}
"""
    )

elif difference < 0:

    st.info(
        f"""
Customer is replacing

**{packs_to_swap} pack(s)**

From **{current_meat}**

To **{new_meat}**

Refund Amount

### ₹{abs(difference):,.2f}
"""
    )

else:

    st.success(
        "No price difference."
    )

summary = pd.DataFrame({

    "Description":[
        "Current Meat",
        "New Meat",
        "Pack Size",
        "Packs Replaced",
        "Current Cost",
        "New Cost",
        "Difference"
    ],

    "Value":[
        current_meat,
        new_meat,
        f"{pack_size} g",
        packs_to_swap,
        f"₹{current_cost:,.2f}",
        f"₹{new_cost:,.2f}",
        f"₹{difference:,.2f}"
    ]

})

st.subheader("Swap Summary")

st.dataframe(
    summary,
    hide_index=True,
    use_container_width=True
)

# ==========================================================
# FINAL SALES DASHBOARD
# ==========================================================

st.divider()

st.header("📊 Sales Dashboard")

left, right = st.columns(2)

# ----------------------------------------------------------
# LEFT SIDE
# ----------------------------------------------------------

with left:

    st.subheader("Subscription Overview")

    st.metric(
        "Plan",
        selected_plan
    )

    st.metric(
        "Pack Size",
        f"{pack_size} g"
    )

    st.metric(
        "Subscription Weeks",
        weeks
    )

    st.metric(
        "Total Packs",
        total_packs
    )

# ----------------------------------------------------------
# RIGHT SIDE
# ----------------------------------------------------------

with right:

    st.subheader("Billing Overview")

    st.metric(
        "Subtotal",
        f"₹{subtotal:,.2f}"
    )

    st.metric(
        "GST (18%)",
        f"₹{gst_amount:,.2f}"
    )

    st.metric(
        "Grand Total",
        f"₹{grand_total:,.2f}"
    )

st.divider()

# ==========================================================
# OPTIONAL SERVICES SUMMARY
# ==========================================================

st.subheader("Selected Optional Services")

service_df = pd.DataFrame({

    "Service":[
        "Split Delivery",
        "Divided Packaging"
    ],

    "Status":[
        "Yes" if split_delivery else "No",
        "Yes" if divided_packaging else "No"
    ]

})

st.dataframe(
    service_df,
    hide_index=True,
    use_container_width=True
)

st.divider()

# ==========================================================
# SALES STATUS
# ==========================================================

st.subheader("Sales Status")

if weekly_packs == 7:

    st.success(
        """
✅ Weekly menu completed

✅ Pricing calculated

✅ GST added

✅ Quote generated

Ready to share with the customer.
"""
    )

else:

    st.warning(
        f"""
Weekly menu is incomplete.

Selected Packs : {weekly_packs}

Required Packs : 7

Please complete the weekly menu before sharing the quotation.
"""
    )

st.divider()

# ==========================================================
# FOOTER
# ==========================================================

st.caption(
    "© Pawfectly Made by Licious | Internal Sales Calculator"
)

