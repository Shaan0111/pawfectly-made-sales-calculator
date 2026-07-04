import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt

# =====================================================
# PAGE CONFIGURATION
# =====================================================

st.set_page_config(
    page_title="Subscription Sales Calculator",
    page_icon="🥩",
    layout="wide"
)

st.title("🥩 Subscription Sales Calculator")

st.caption("Internal Sales Tool")

st.divider()

# =====================================================
# PLAN MASTER
# =====================================================

PLAN_MASTER = {

    "Weekly": {
        "weeks": 1,
        "packs": 7,
        "split_delivery": 50,
        "packaging": 150
    },

    "Monthly": {
        "weeks": 4,
        "packs": 28,
        "split_delivery": 200,
        "packaging": 600
    },

    "Quarterly": {
        "weeks": 12,
        "packs": 84,
        "split_delivery": 600,
        "packaging": 1800
    },

    "Half-Yearly": {
        "weeks": 24,
        "packs": 168,
        "split_delivery": 1200,
        "packaging": 3600
    }

}

# =====================================================
# MEAT MASTER
# =====================================================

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

# =====================================================
# PLAN
# =====================================================

st.header("📦 Subscription Plan")

left,right = st.columns(2)

with left:

    selected_plan = st.selectbox(
        "Select Plan",
        list(PLAN_MASTER.keys())
    )

weeks = PLAN_MASTER[selected_plan]["weeks"]

required_packs = PLAN_MASTER[selected_plan]["packs"]

with right:

    st.metric(
        "Total Packs",
        required_packs
    )

st.divider()

# =====================================================
# PACK SIZE
# =====================================================

# =====================================================
# PACK SIZE
# =====================================================

st.header("📦 Pack Configuration")

quantity_per_pack = st.number_input(
    "Quantity Per Pack (grams)",
    min_value=1,      # Allows 1g, 10g, 20g, etc.
    value=350,
    step=1            # Increase/decrease by 1 gram
)

st.info(
    f"""
Every pack in this subscription will contain **{quantity_per_pack} g**.

"""
)

st.divider()

# =====================================================
# OPTIONAL SERVICES
# =====================================================

st.header("🚚 Optional Services")

left,right = st.columns(2)

with left:

    split_delivery = st.checkbox(
        "Split Delivery"
    )

with right:

    divided_packaging = st.checkbox(
        "Divided Packaging"
    )

st.divider()

# =====================================================
# WEEKLY MEAT DISTRIBUTION
# =====================================================

st.header("🥩 Weekly Meat Distribution")

st.write(
    "Enter how many packs of each meat type the customer wants every week."
)

weekly_df = MEAT_MASTER.copy()

weekly_df["Packs / Week"] = [0,0,0,0]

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

            step=1

        )

    }

)

st.divider()

# =====================================================
# VALIDATION
# =====================================================

weekly_packs = weekly_df["Packs / Week"].sum()

remaining = 7 - weekly_packs

left,right = st.columns(2)

with left:

    st.metric(
        "Weekly Packs Selected",
        weekly_packs
    )

with right:

    st.metric(
        "Required Weekly Packs",
        7
    )

if weekly_packs == 7:

    st.success(
        "✅ Weekly Menu Completed"
    )

elif weekly_packs < 7:

    st.warning(
        f"Add {remaining} More Pack(s)"
    )

else:

    st.error(
        f"Remove {abs(remaining)} Pack(s)"
    )
# =====================================================
# COST CALCULATIONS
# =====================================================

st.divider()

st.header("💰 Cost Calculation")

# -----------------------------------------------------
# Cost of One Pack
# Formula:
# (Price per Kg / 1000) × Quantity Per Pack
# -----------------------------------------------------

weekly_df["Cost / Pack"] = (
    (weekly_df["Price / Kg"] / 1000)
    * quantity_per_pack
)

# -----------------------------------------------------
# Weekly Cost
# -----------------------------------------------------

weekly_df["Weekly Cost"] = (
    weekly_df["Cost / Pack"]
    * weekly_df["Packs / Week"]
)

# -----------------------------------------------------
# Subscription Cost
# -----------------------------------------------------

weekly_df["Subscription Cost"] = (
    weekly_df["Weekly Cost"]
    * weeks
)

# -----------------------------------------------------
# Totals
# -----------------------------------------------------

weekly_cost = weekly_df["Weekly Cost"].sum()

subscription_cost = weekly_df["Subscription Cost"].sum()

# =====================================================
# OPTIONAL CHARGES
# =====================================================

split_delivery_charge = 0

if split_delivery:

    split_delivery_charge = PLAN_MASTER[selected_plan]["split_delivery"]

packaging_charge = 0

if divided_packaging:

    packaging_charge = PLAN_MASTER[selected_plan]["packaging"]

grand_total = (
    subscription_cost
    + split_delivery_charge
    + packaging_charge
)

# =====================================================
# KPI CARDS
# =====================================================

st.divider()

k1, k2, k3, k4 = st.columns(4)

k1.metric(
    "Weekly Cost",
    f"₹{weekly_cost:,.2f}"
)

k2.metric(
    "Subscription Cost",
    f"₹{subscription_cost:,.2f}"
)

k3.metric(
    "Optional Charges",
    f"₹{split_delivery_charge + packaging_charge:,.2f}"
)

k4.metric(
    "Grand Total",
    f"₹{grand_total:,.2f}"
)

# =====================================================
# DETAILED CALCULATION
# =====================================================

st.divider()

st.header("📋 Cost Breakdown")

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

# =====================================================
# DELIVERY SCHEDULE
# =====================================================

st.divider()

st.header("🚚 Delivery Schedule")

delivery_df = pd.DataFrame({
    "Plan": [
        "Weekly",
        "Monthly",
        "Quarterly",
        "Half-Yearly"
    ],
    "Weeks": [
        1,
        4,
        12,
        24
    ],
    "Packs / Week": [
        7,
        7,
        7,
        7
    ],
    "Total Packs": [
        7,
        28,
        84,
        168
    ]
})

selected_delivery = delivery_df[
    delivery_df["Plan"] == selected_plan
]

st.dataframe(
    selected_delivery,
    hide_index=True,
    use_container_width=True
)

# =====================================================
# INVOICE SUMMARY
# =====================================================

st.divider()

st.header("🧾 Invoice Summary")

invoice = pd.DataFrame({

    "Description":[
        "Subscription Plan",
        "Weeks",
        "Pack Size",
        "Weekly Packs",
        "Total Packs",
        "Weekly Cost",
        "Subscription Cost",
        "Split Delivery",
        "Packaging",
        "Grand Total"
    ],

    "Value":[
        selected_plan,
        weeks,
        f"{quantity_per_pack} g",
        7,
        required_packs,
        f"₹{weekly_cost:,.2f}",
        f"₹{subscription_cost:,.2f}",
        f"₹{split_delivery_charge:,.2f}",
        f"₹{packaging_charge:,.2f}",
        f"₹{grand_total:,.2f}"
    ]

})

st.dataframe(
    invoice,
    hide_index=True,
    use_container_width=True
)

# =====================================================
# COST BREAKDOWN CHART
# =====================================================

st.divider()

st.header("📊 Cost Breakdown")

chart = pd.DataFrame({

    "Category":[
        "Subscription",
        "Split Delivery",
        "Packaging"
    ],

    "Amount":[
        subscription_cost,
        split_delivery_charge,
        packaging_charge
    ]

})

st.bar_chart(
    chart,
    x="Category",
    y="Amount"
)

# =====================================================
# SALES QUOTATION
# =====================================================

st.divider()

st.header("💬 Sales Quote")

quote = f"""
SUBSCRIPTION QUOTATION

Plan              : {selected_plan}

Pack Size         : {quantity_per_pack} g

Weekly Packs      : 7

Subscription Weeks: {weeks}

Total Packs       : {required_packs}

------------------------------------

Weekly Cost       : ₹{weekly_cost:,.2f}

Subscription Cost : ₹{subscription_cost:,.2f}

Split Delivery    : ₹{split_delivery_charge:,.2f}

Packaging         : ₹{packaging_charge:,.2f}

------------------------------------

GRAND TOTAL

₹{grand_total:,.2f}
"""

st.text_area(
    "Copy & Share",
    quote,
    height=300
)

# =====================================================
# READY CHECK
# =====================================================

st.divider()

if weekly_packs == 7:

    st.success(
        "✅ Weekly menu is complete. Quote is ready to share."
    )

else:

    st.error(
        "❌ Weekly menu must contain exactly 7 packs before sharing the quote."
    )
# ==========================================================
# MEAT SWAP CALCULATOR
# ==========================================================

st.divider()

st.header("🔄 Meat Swap Calculator")

st.write(
    "Calculate the additional amount to collect or refund when a customer swaps meat types."
)

# ----------------------------------------------------------
# Current Meat
# ----------------------------------------------------------

left, right = st.columns(2)

with left:

    current_meat = st.selectbox(
        "Current Meat Type",
        MEAT_MASTER["Meat Type"],
        key="current_meat"
    )

with right:

    new_meat = st.selectbox(
        "New Meat Type",
        MEAT_MASTER["Meat Type"],
        key="new_meat"
    )

packs_to_swap = st.number_input(
    "Number of Packs to Swap",
    min_value=1,
    value=1,
    step=1
)

# ----------------------------------------------------------
# Prices
# ----------------------------------------------------------

current_price = MEAT_MASTER.loc[
    MEAT_MASTER["Meat Type"] == current_meat,
    "Price / Kg"
].values[0]

new_price = MEAT_MASTER.loc[
    MEAT_MASTER["Meat Type"] == new_meat,
    "Price / Kg"
].values[0]

# ----------------------------------------------------------
# Cost Per Pack
# ----------------------------------------------------------

current_cost_per_pack = (
    current_price / 1000
) * quantity_per_pack

new_cost_per_pack = (
    new_price / 1000
) * quantity_per_pack

# ----------------------------------------------------------
# Swap Cost
# ----------------------------------------------------------

current_total = (
    current_cost_per_pack
    * packs_to_swap
)

new_total = (
    new_cost_per_pack
    * packs_to_swap
)

difference = new_total - current_total

st.divider()

m1, m2, m3 = st.columns(3)

m1.metric(
    "Current Cost",
    f"₹{current_total:,.2f}"
)

m2.metric(
    "New Cost",
    f"₹{new_total:,.2f}"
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

# ----------------------------------------------------------
# Result
# ----------------------------------------------------------

st.divider()

if difference > 0:

    st.success(
        f"""
Customer is changing **{packs_to_swap} pack(s)**

From **{current_meat}**

To **{new_meat}**

Pack Size : **{quantity_per_pack} g**

Additional Amount to Collect

### ₹{difference:,.2f}
"""
    )

elif difference < 0:

    st.info(
        f"""
Customer is changing **{packs_to_swap} pack(s)**

From **{current_meat}**

To **{new_meat}**

Pack Size : **{quantity_per_pack} g**

Refund / Credit

### ₹{abs(difference):,.2f}
"""
    )

else:

    st.success("No price difference.")

# ----------------------------------------------------------
# Swap Summary
# ----------------------------------------------------------

summary = pd.DataFrame({

    "Description":[
        "Current Meat",
        "New Meat",
        "Pack Size",
        "Packs Swapped",
        "Current Cost",
        "New Cost",
        "Difference"
    ],

    "Value":[
        current_meat,
        new_meat,
        f"{quantity_per_pack} g",
        packs_to_swap,
        f"₹{current_total:,.2f}",
        f"₹{new_total:,.2f}",
        f"₹{difference:,.2f}"
    ]

})

st.subheader("Swap Summary")

st.dataframe(
    summary,
    hide_index=True,
    use_container_width=True
)    
