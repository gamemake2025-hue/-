import tkinter as tk
from tkinter import messagebox
import random

class CircuitEscapePro:
    def __init__(self, root):
        self.root = root
        self.root.title("ECTRIC CIRCUIT GAME")
        self.root.geometry("600x940")
        self.root.configure(bg="#0f0f11")
        self.root.resizable(False, False)

        self.level = 1
        self.max_level = 30
        self.energy = 100
        self.correct_count = 0
        self.total_score = 0

        # 完整30題（日本中2程度 + 詳細解説）
        self.questions = [
            {"q": "直列回路では、電流の大きさはどうなりますか？",
             "options": ["全部同じ", "抵抗の大きいところで小さくなる", "抵抗の小さいところで大きくなる"],
             "correct": 0,
             "ok": "正解！直列では電流はどこでも同じ大きさです。",
             "explain": "直列回路では電流は一本道なので、どの部分でも電流の大きさは同じになります。（Iは一定）"},
            {"q": "並列回路で、1つの枝の電球を外すと他の電球はどうなる？",
             "options": ["全部消える", "他の電球は点き続ける", "全部明るくなる"],
             "correct": 1,
             "ok": "正解！並列なので他の枝の電流は影響を受けません。",
             "explain": "並列回路では、各枝の電流は独立しているので、1つ外しても他の電球は点灯し続けます。"},
            {"q": "抵抗Rの両端に電圧Vがかかっているとき、流れる電流Iは？",
             "options": ["I = V × R", "I = V ÷ R", "I = R ÷ V"],
             "correct": 1,
             "ok": "正解！I = V ÷ R です。",
             "explain": "オームの法則：電流 I = 電圧 V ÷ 抵抗 R"},
            {"q": "2つの同じ抵抗Rを直列につなぐと、合成抵抗は？",
             "options": ["R", "2R", "R/2"],
             "correct": 1,
             "ok": "正解！直列では抵抗は足し算されます。",
             "explain": "直列の合成抵抗 = R + R = 2R"},
            {"q": "2つの同じ抵抗Rを並列につなぐと、合成抵抗は？",
             "options": ["2R", "R", "R/2"],
             "correct": 2,
             "ok": "正解！並列では抵抗は小さくなります。",
             "explain": "同じ抵抗Rを2つ並列につなぐと、合成抵抗 = R/2 になります。"},
            {"q": "日本の家庭用コンセントの電圧は約何V？",
             "options": ["12V", "100V", "220V"],
             "correct": 1,
             "ok": "正解！日本は100Vです。",
             "explain": "日本の家庭用電源電圧は100V（50Hzまたは60Hzの地域差あり）"},
            {"q": "電圧が同じで抵抗が2倍になると、電流はどうなる？",
             "options": ["2倍になる", "半分になる", "変わらない"],
             "correct": 1,
             "ok": "正解！抵抗が大きくなると電流は小さくなります。",
             "explain": "I = V/R より、Rが2倍になると電流Iは半分になります。"},
            {"q": "学校で習う電流の向きは？",
             "options": ["マイナス→プラス", "プラス→マイナス", "どちらでもいい"],
             "correct": 1,
             "ok": "正解！プラスからマイナスへ流れるとします。",
             "explain": "実際の電子はマイナス→プラスに動きますが、物理の授業では慣習的にプラス→マイナスとします。"},
            {"q": "導体の抵抗に影響しないものは？",
             "options": ["長さ", "断面積", "色"],
             "correct": 2,
             "ok": "正解！色は抵抗に関係ありません。",
             "explain": "抵抗は長さ・断面積・材質・温度で決まり、色は関係ありません。"},
            {"q": "同じ電球で、電流が大きい方が明るくなるのはなぜ？",
             "options": ["電力が大きくなるから", "抵抗が小さくなるから", "電圧が上がるから"],
             "correct": 0,
             "ok": "正解！電力が大きいほど明るくなります。",
             "explain": "電力 P = I²R なので、電流Iが大きいほど電力が大きくなり、電球が明るくなります。"},
            {"q": "直列回路で抵抗の大きい方に電圧はどうなる？",
             "options": ["大きくかかる", "小さくかかる", "同じになる"],
             "correct": 0,
             "ok": "正解！抵抗が大きい方に大きな電圧がかかります。",
             "explain": "V = IR より、抵抗Rが大きい部分に大きな電圧降下が生じます。"},
            {"q": "並列回路では、各枝にかかる電圧は？",
             "options": ["全部同じ", "抵抗に比例する", "電流に比例する"],
             "correct": 0,
             "ok": "正解！並列では電圧は共通です。",
             "explain": "並列回路では全ての枝にかかる電圧は同じになります。（Vは一定）"},
            {"q": "電流が1A、電圧が5Vのときの抵抗は何Ω？",
             "options": ["0.2Ω", "5Ω", "6Ω"],
             "correct": 1,
             "ok": "正解！R = V ÷ I = 5Ωです。",
             "explain": "オームの法則より R = V / I = 5V / 1A = 5Ω"},
            {"q": "電力の単位は次のうちどれ？",
             "options": ["ジュール", "ワット", "アンペア"],
             "correct": 1,
             "ok": "正解！電力の単位はワット(W)です。",
             "explain": "電力 P = V × I の単位はワット(W)になります。"},
            {"q": "短絡（ショート）するとどうなる？",
             "options": ["電流が非常に大きくなる", "電圧が大きくなる", "抵抗が大きくなる"],
             "correct": 0,
             "ok": "正解！抵抗がほぼ0になるので電流が非常に大きくなります。",
             "explain": "短絡時は抵抗がほぼゼロになるため、大きな電流が流れ、危険です。"},
            {"q": "3つの同じ抵抗を直列につなぐと合成抵抗は？（元の抵抗をRとする）",
             "options": ["R", "3R", "R/3"],
             "correct": 1,
             "ok": "正解！直列は抵抗が足される。",
             "explain": "R + R + R = 3R"},
            {"q": "電池の電圧が同じ場合、抵抗が小さい電球の方が？",
             "options": ["暗い", "明るい", "同じ明るさ"],
             "correct": 1,
             "ok": "正解！抵抗が小さいと電流が大きくなるので明るくなります。",
             "explain": "I = V/R より、Rが小さいとIが大きくなり、電力P = I²Rも大きくなります。"},
            {"q": "並列に接続した抵抗の合成抵抗は元の抵抗より？",
             "options": ["大きくなる", "小さくなる", "変わらない"],
             "correct": 1,
             "ok": "正解！並列では合成抵抗は小さくなります。",
             "explain": "並列回路では電流の通り道が増えるため、全体の抵抗が小さくなります。"},
            {"q": "電流計は回路のどこに接続する？",
             "options": ["直列に", "並列に", "どちらでもいい"],
             "correct": 0,
             "ok": "正解！電流計は直列に接続します。",
             "explain": "電流を正確に測るため、回路を切って直列に接続します。"},
            {"q": "電圧計は回路のどこに接続する？",
             "options": ["直列に", "並列に", "どちらでもいい"],
             "correct": 1,
             "ok": "正解！電圧計は並列に接続します。",
             "explain": "電圧を測るため、測りたい部分に並列に接続します。"},
            {"q": "家庭のコンセントにたくさんの家電をつなぐと危険な理由は？",
             "options": ["電圧が上がる", "電流が大きくなりすぎる", "抵抗が大きくなる"],
             "correct": 1,
             "ok": "正解！過大な電流が流れて危険です。",
             "explain": "コンセントには許容電流があり、それを超えると発熱・火災の危険があります。"},
            {"q": "電球に流れる電流が0.5A、電圧が100Vのときの電力は？",
             "options": ["50W", "200W", "50J"],
             "correct": 0,
             "ok": "正解！P = V × I = 50Wです。",
             "explain": "電力 P = 電圧 V × 電流 I = 100V × 0.5A = 50W"},
            {"q": "直列回路で電池の電圧が12V、抵抗が3つ同じなら各抵抗にかかる電圧は？",
             "options": ["12Vずつ", "4Vずつ", "0V"],
             "correct": 1,
             "ok": "正解！3等分されます。",
             "explain": "直列では合計電圧が各抵抗に分配され、同じ抵抗なら等しく分かれます（12V ÷ 3 = 4V）"},
            {"q": "以下のうち導体ではないものは？",
             "options": ["銅", "アルミニウム", "ゴム"],
             "correct": 2,
             "ok": "正解！ゴムは絶縁体です。",
             "explain": "ゴムは電気を通しにくい絶縁体で、コードの被覆などに使われます。"},
            {"q": "オームの法則が成り立つのはどんな抵抗？",
             "options": ["半導体だけ", "金属などのオーム抵抗", "電池の中だけ"],
             "correct": 1,
             "ok": "正解！金属導体などのオーム抵抗で成り立ちます。",
             "explain": "オームの法則は温度などが一定のときの金属導体などで成り立つ関係です。"},
            {"q": "電気が危険な理由の主なものは？",
             "options": ["電流が人体を通ると心臓に影響する", "電圧が高いだけ", "明るすぎるから"],
             "correct": 0,
             "ok": "正解！電流が人体を通ると非常に危険です。",
             "explain": "特に心臓を通過する数十mA以上の電流は心室細動を引き起こす可能性があります。"},
            {"q": "問題！中2で習った電流・電圧・抵抗の関係を全部覚えた？",
             "options": ["はい！全部覚えた！", "まだちょっと…", "忘れちゃった…"],
             "correct": 0,
             "ok": "素晴らしい！中2電学マスターだ！⚡️",
             "explain": "お疲れ様でした！直列・並列・オームの法則・電力など、中2で習う重要なポイントをしっかり復習できましたね！"}
        ]

        random.shuffle(self.questions)

        # 標題
        tk.Label(root, text="ECTRIC CIRCUIT GAME", font=("Helvetica", 36, "bold"),
                 bg="#0f0f11", fg="#00ff9d").pack(pady=(40, 10))

        # 狀態列 - 全用 pack 方式，SCORE 靠右
        status_frame = tk.Frame(root, bg="#0f0f11")
        status_frame.pack(pady=(10, 30), fill="x", padx=100)

        # 左邊：關卡
        self.level_label = tk.Label(status_frame,
                                    text=f"STAGE {self.level} / {self.max_level}",
                                    font=("Helvetica", 18, "bold"),
                                    bg="#0f0f11", fg="#cccccc")
        self.level_label.pack(side="left", padx=10)

        # 中間推擠空間（讓 SCORE 更靠右）
        tk.Label(status_frame, text="", width=15, bg="#0f0f11").pack(side="left")

        # 右邊：分數（靠最右）
        self.score_label = tk.Label(status_frame,
                                    text=f"SCORE: 0",
                                    font=("Helvetica", 15, "bold"),
                                    bg="#0f0f11", fg="#ffd700")
        self.score_label.pack(side="right", padx=(0, 10))

        # 能量條（放在下一行，獨立框架）
        energy_frame = tk.Frame(root, bg="#0f0f11")
        energy_frame.pack(pady=5, fill="x", padx=100)

        self.energy_percent = tk.Label(energy_frame,
                                       text="HP : 100%",
                                       font=("Helvetica", 18, "bold"),
                                       bg="#0f0f11", fg="#00ff9d")
        self.energy_percent.pack(anchor="e")

        self.energy_bar = tk.Canvas(energy_frame, width=200, height=24,
                                    bg="#1e1e24", highlightthickness=0)
        self.energy_bar.pack(anchor="e")

        # 問題
        self.q_label = tk.Label(root, text="",
                                font=("Meiryo", 22, "bold"),
                                wraplength=520, justify="center",
                                bg="#0f0f11", fg="white")
        self.q_label.pack(pady=(30, 50))

        # 按鈕
        self.btn_frame = tk.Frame(root, bg="#0f0f11")
        self.btn_frame.pack(pady=20, padx=60, fill="both")

        self.buttons = []
        for _ in range(3):
            btn = tk.Button(self.btn_frame, text="",
                            font=("Meiryo", 19, "bold"),
                            bg="#1e1e24", fg="white",
                            activebackground="#00cc88",
                            activeforeground="black",
                            relief="flat", bd=0,
                            width=38, height=4,
                            padx=30, pady=35,
                            cursor="hand2",
                            wraplength=400,
                            justify="center")
            btn.pack(pady=16, fill="x")
            btn.bind("<Enter>", lambda e, b=btn: b.config(bg="#2a2a35"))
            btn.bind("<Leave>", lambda e, b=btn: b.config(bg="#1e1e24"))
            self.buttons.append(btn)

        # 結果顯示
        self.result = tk.Label(root, text="Choose correct road！⚡️",
                               font=("Helvetica", 16, "italic"),
                               bg="#0f0f11", fg="#00ff9d", wraplength=540)
        self.result.pack(pady=(20, 60))

        self.show_level()

    def update_status(self):
        percent = int(self.energy)
        color = "#00ff9d" if percent > 60 else "#ffcc00" if percent > 30 else "#ff4d4d"

        self.energy_percent.config(text=f"HP : {percent}%", fg=color)
        self.score_label.config(text=f"SCORE: {self.total_score}")

        bar_width = int(200 * (self.energy / 100))
        self.energy_bar.delete("all")
        self.energy_bar.create_rectangle(0, 0, bar_width, 24, fill=color, outline="")
        self.energy_bar.create_rectangle(bar_width, 0, 200, 24, fill="#1e1e24", outline="")

    def show_level(self):
        if self.level > self.max_level:
            final_msg = (
                f"🎉 CLEAR! 🎉\n\n"
                f"Your score is: {self.total_score}\n"
                "⚡️👑 You are the Electric Circuit Master! ⚡️👑"
            )
            messagebox.showinfo("ECTRIC CIRCUIT MASTER", final_msg)
            self.root.quit()
            return

        q = self.questions[self.level-1]
        self.q_label.config(text=q["q"])
        self.level_label.config(text=f"STAGE {self.level} / {self.max_level}")
        self.result.config(text="Choose correct road！⚡️", fg="#00ff9d")

        self.update_status()

        for i, btn in enumerate(self.buttons):
            btn.config(text=q["options"][i],
                       command=lambda idx=i: self.choose(idx),
                       state="normal",
                       bg="#1e1e24")

    def choose(self, idx):
        q = self.questions[self.level-1]

        for btn in self.buttons:
            btn.config(state="disabled")

        for i, btn in enumerate(self.buttons):
            if i == q["correct"]:
                btn.config(bg="#00cc88")
            elif i == idx:
                btn.config(bg="#ff4d4d")

        is_correct = (idx == q["correct"])

        if is_correct:
            self.correct_count += 1
            self.total_score += 100
            msg = q["ok"] + "\n\nexplain: " + q["explain"]
            self.result.config(text=msg + "\n+100 points", fg="#00ff9d")
            self.energy = min(100, self.energy + 15)

            if self.level % 5 == 0:
                self.total_score += 300
                self.energy = min(100, self.energy + 20)
                self.result.config(text=msg + "\n+100 points + 300 bonus (every 5 stages！)", fg="#ffd700")
        else:
            self.total_score -= 30
            msg = "wrong…  -35% HP\n\nexplain: " + q["explain"]
            self.result.config(text=msg + "\n-30 points", fg="#ff4d4d")
            self.energy -= 35

        self.update_status()

        if self.energy <= 0:
            self.result.config(text="💀 GAME OVER 💀\nscore: " + str(self.total_score), fg="#ff4d4d")
            self.root.after(3000, lambda: messagebox.showerror("GAME OVER",
                f"HP is 0...\nYour final score: {self.total_score}\n"))
            self.root.after(4500, self.root.quit)
            return

        self.root.after(4200, self.next_level)

    def next_level(self):
        self.level += 1
        self.show_level()


if __name__ == "__main__":
    root = tk.Tk()
    app = CircuitEscapePro(root)
    root.mainloop()
