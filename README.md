import streamlit as st
import random
import hashlib
import openai

# -------------【設定頁面】-------------
st.set_page_config(
    page_title="💞 靈魂配對儀 SoulMatch AI",
    page_icon="💘",
    layout="centered"
)

# -------------【標題】-------------
st.markdown("<h1 style='text-align:center;'>💞 靈魂配對儀 SoulMatch AI</h1>", unsafe_allow_html=True)
st.write("輸入你與對方的名字，AI 將為你們生成專屬的靈魂契合分析 💖")

# -------------【輸入欄位】-------------
name1 = st.text_input("你的名字：", "")
name2 = st.text_input("對方的名字：", "")

# -------------【AI 描述生成函數】-------------
def ai_love_description(name1, name2, match_rate):
    prompt = f"請用浪漫又有趣的語氣，寫一句約 50 字的中文描述，說明 {name1} 和 {name2} 之間 {match_rate}% 的靈魂契合度。"
    try:
        openai.api_key = st.secrets.get("OPENAI_API_KEY", "")
        if not openai.api_key:
            return f"💡（示範模式）{name1} 和 {name2} 的關係像星空中閃爍的兩顆星，時遠時近，卻始終相互吸引。"
        response = openai.ChatCompletion.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": prompt}]
        )
        return response.choices[0].message.content.strip()
    except Exception as e:
        return f"✨ AI 描述暫時無法生成，請稍後再試～（錯誤：{e}）"

# -------------【計算配對率】-------------
def get_match_rate(n1, n2):
    key = n1.lower().strip() + n2.lower().strip()
    seed = int(hashlib.md5(key.encode()).hexdigest(), 16)
    random.seed(seed)
    return random.randint(40, 100)

# -------------【主按鈕】-------------
if st.button("開始測驗 💘"):
    if not name1.strip() or not name2.strip():
        st.warning("請輸入兩個名字喔！💡")
    else:
        match_rate = get_match_rate(name1, name2)
        st.subheader(f"💖 靈魂契合度：{match_rate}%")
        st.image("https://source.unsplash.com/600x350/?love,heart,romance", caption="靈魂共鳴 💞")

        desc = ai_love_description(name1, name2, match_rate)
        st.write(desc)

        # 贊助金流
        st.markdown("---")
        st.markdown(
            """
            <div style='text-align:center;'>
                <p>💝 想看更深入的靈魂分析？</p>
                <a href='https://www.buymeacoffee.com/YOURNAME' target='_blank'>
                    <img src='https://img.buymeacoffee.com/button-api/?text=贊助我解鎖完整版&emoji=💘&slug=YOURNAME&button_colour=ff69b4&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff' width='230'>
                </a>
            </div>
            """,
            unsafe_allow_html=True
        )

        # 一鍵分享文字
        st.markdown("---")
        share_text = f"💞 我和 {name2} 的靈魂契合度是 {match_rate}%！你也來測 👉 https://你的app名稱.streamlit.app"
        st.text_area("🔗 複製以下文字分享給朋友：", share_text, height=70)
        st.caption("貼到 IG、LINE、限時動態都可以喔～")

# 頁尾
st.markdown("---")
st.markdown("<p style='text-align:center;'>💘 Powered by ChatGPT × 你的創意 | 2025</p>", unsafe_allow_html=True)
