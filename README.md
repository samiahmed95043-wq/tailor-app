import streamlit as st
from datetime import date

st.set_page_config(page_title="نموذج تفصيل ثوب", layout="wide")

st.title("نموذج طلب تفصيل ثوب رجالي")

# -----------------------------
# معلومات العميل
# -----------------------------
st.subheader("معلومات العميل")

col1, col2, col3 = st.columns(3)

with col1:
    customer_name = st.text_input("اسم العميل")

with col2:
    quantity = st.number_input("العدد", min_value=1, value=1)

with col3:
    fabric_type = st.text_input("نوع الأقمشة")

col4, col5 = st.columns(2)

with col4:
    order_date = st.date_input("تاريخ التفصيل", date.today())

with col5:
    delivery_date = st.date_input("تاريخ التسليم")

# -----------------------------
# نوع الأكمام والتفصيل
# -----------------------------
st.subheader("تفاصيل الأكمام والياقة")

sleeve_type = st.selectbox(
    "نوع اليد",
    [
        "يد سادة",
        "يد كبك سادة",
        "عادي جينزور",
        "كبك قماش",
        "كبك جينزور"
    ]
)

collar_type = st.selectbox(
    "نوع الرقبة",
    [
        "رقبة سادة دبل",
        "رقبة سادة خفيف"
    ]
)

pocket = st.checkbox("جيب جوال")
no_padding = st.checkbox("جيب بدون حشوة")

# -----------------------------
# المقاسات
# -----------------------------
st.subheader("المقاسات")

c1, c2, c3 = st.columns(3)

with c1:
    length = st.number_input("الطول")

with c2:
    shoulder = st.number_input("الكتف")

with c3:
    sleeve_length = st.number_input("طول اليد")

c4, c5, c6 = st.columns(3)

with c4:
    neck = st.number_input("الرقبة")

with c5:
    chest = st.number_input("الوسع")

with c6:
    hand_width = st.number_input("وسع اليد")

# -----------------------------
# نوع الخياطة
# -----------------------------
st.subheader("نوع الخياطة")

sewing_type = st.radio(
    "اختر نوع الخياطة",
    [
        "دسة",
        "دستين",
        "قطري",
        "كويتي كامل",
        "كويتي كر وأمام"
    ]
)

# -----------------------------
# ملاحظات
# -----------------------------
notes = st.text_area("ملاحظات")

# -----------------------------
# الحسابات
# -----------------------------
st.subheader("الحسابات")

col7, col8, col9 = st.columns(3)

with col7:
    total = st.number_input("المجموع", value=0.0)

with col8:
    paid = st.number_input("المبلغ المدفوع", value=0.0)

with col9:
    vat = total * 0.15
    st.write(f"القيمة المضافة 15%: {vat:.2f}")

remaining = total + vat - paid

st.write(f"المبلغ المتبقي: {remaining:.2f}")

# -----------------------------
# زر الحفظ
# -----------------------------
if st.button("حفظ الطلب"):
    data = {
        "اسم العميل": customer_name,
        "العدد": quantity,
        "نوع القماش": fabric_type,
        "تاريخ التفصيل": order_date,
        "تاريخ التسليم": delivery_date,
        "نوع اليد": sleeve_type,
        "نوع الرقبة": collar_type,
        "نوع الخياطة": sewing_type,
        "الملاحظات": notes,
        "المجموع": total,
        "المدفوع": paid,
        "المتبقي": remaining
    }

    st.success("تم حفظ الطلب بنجاح")
    st.json(data)
