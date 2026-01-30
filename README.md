# Quiz-ISO2700
import streamlit as st
import random

# --------------------------------
# CLASE QUESTION
# --------------------------------
class Question:
    def __init__(self, text, options, correct):
        self.text = text
        self.options = options
        self.correct = correct

    def get_shuffled_options(self):
        shuffled = self.options.copy()
        random.shuffle(shuffled)
        return shuffled


# --------------------------------
# CLASE QUIZ
# --------------------------------
class Quiz:
    def __init__(self, questions):
        self.questions = questions
        self.points_per_question = 2

    def shuffle_questions(self):
        random.shuffle(self.questions)


# --------------------------------
# DATOS DEL QUIZ
# --------------------------------
def load_questions():
    return [
        Question("¿Cuántos años tienes?", ["12", "13", "34"], "34"),
        Question("¿Cuál es tu nombre?", ["Alan", "Rosa", "Pancho"], "Alan"),
        Question("¿De dónde eres?", ["USA", "México", "Berlín"], "México"),
        Question("¿Cuál es tu apellido?", ["Rivera", "Robles", "River"], "Rivera"),
        Question("¿De qué región eres?", ["Colombia", "Guatemala", "Rusia"], "Rusia"),
    ]


# --------------------------------
# INICIALIZAR SESSION STATE
# --------------------------------
if "quiz" not in st.session_state:
    quiz = Quiz(load_questions())
    quiz.shuffle_questions()
    st.session_state.quiz = quiz
    st.session_state.index = 0
    st.session_state.score = 0
    st.session_state.current_options = None

quiz = st.session_state.quiz

# --------------------------------
# INTERFAZ STREAMLIT
# --------------------------------
st.title("📝 Quiz interactivo (POO + Streamlit)")

if st.session_state.index < len(quiz.questions):
    q = quiz.questions[st.session_state.index]

    st.subheader(f"Pregunta {st.session_state.index + 1} de {len(quiz.questions)}")
    st.write(q.text)

    # Mezclar opciones solo una vez por pregunta
    if st.session_state.current_options is None:
        st.session_state.current_options = q.get_shuffled_options()

    labels = ["A", "B", "C"]
    option_map = dict(zip(labels, st.session_state.current_options))

    selected = st.radio(
        "Selecciona una respuesta:",
        labels,
        format_func=lambda x: f"{x}. {option_map[x]}"
    )

    if st.button("Responder"):
        if option_map[selected] == q.correct:
            st.session_state.score += quiz.points_per_question
            st.success("✅ Correcto")
        else:
            st.error(f"❌ Incorrecto. Respuesta correcta: {q.correct}")

        st.session_state.index += 1
        st.session_state.current_options = None
        st.experimental_rerun()

else:
    max_score = len(quiz.questions) * quiz.points_per_question
    final_grade = (st.session_state.score / max_score) * 10

    st.success("🎉 Quiz finalizado")
    st.write(f"**Puntaje obtenido:** {st.session_state.score} de {max_score}")
    st.write(f"**Calificación final:** {final_grade:.1f} / 10")

    if st.button("Reiniciar Quiz"):
        for key in st.session_state.keys():
            del st.session_state[key]
        st.experimental_rerun()
