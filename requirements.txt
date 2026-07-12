import streamlit as st

st.set_page_config(page_title="SSE Solar", layout="wide")

st.markdown("""
<style>
.stApp { background: linear-gradient(135deg, #0a192f 0%, #112240 100%); }
h1 { color: #64ffda!important; text-align: center; }
.stButton>button { background-color: #64ffda; color: #0a192f; font-weight: bold; }
</style>
""", unsafe_allow_html=True)

st.title("☀️ شركة SSE للطاقة الشمسية")
st.markdown("### مرحباً بك في منصة الحسابات")

st.divider()

login_type = st.radio(
    "اختر طريقة تسجيل الدخول:",
    ["🔑 الدخول بالايميل", "🏢 دخول الشركة"],
    horizontal=True
)

col1, col2, col3 = st.columns([1,2,1])
with col2:
    if st.button("متابعة", use_container_width=True):
        if login_type == "🔑 الدخول بالايميل":
            st.switch_page("pages/01_تسجيل_الدخول.py")
        elif login_type == "🏢 دخول الشركة":
            st.switch_page("pages/02_دخول_الشركة.py")

st.caption("💡 اختاري الطريقة المناسبة واضغطي متابعة")
