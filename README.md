import streamlit as st
from deep_translator import GoogleTranslator
st.set_page_config(page_title="Translator", page_icon="🌍", layout="centered")

st.markdown("""
    <style>
    .stTextArea textarea {
        border-radius: 10px;
    }
    .stButton button {
        background-color: #4CAF50;
        color: white;
        border-radius: 8px;
    }
    </style>
""", unsafe_allow_html=True)
import streamlit as st
from deep_translator import GoogleTranslator

st.title("🌍 Language Translator")

text = st.text_area("Enter text")

source = st.selectbox("From", ["auto", "en", "hi", "ta", "fr", "de"])
target = st.selectbox("To", ["en", "hi", "ta", "fr", "de"])

if st.button("Translate"):
    if text:
        translated = GoogleTranslator(source=source, target=target).translate(text)
        st.subheader("Translated Text")
        st.success(translated)
    else:
        st.warning("Please enter text")

if st.button("🔄 Swap"):
    source, target = target, source

    if text:
        translated = GoogleTranslator(source=source, target=target).translate(text)
        st.success(translated)
