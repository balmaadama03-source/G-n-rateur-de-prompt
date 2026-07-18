# G-n-rateur-de-prompt
Aide les futurs utilisateurs à se professionnaliser dans l’écriture des Prompts 
import streamlit as st
from groq import Groq

# Configuration de la page Streamlit
st.set_page_config(page_title="Générateur de Prompt Mobile", page_icon="📝")

# Empêcher le zoom automatique gênant sur les navigateurs mobiles (iOS/Android)
st.markdown(
    '<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">',
    unsafe_allow_html=True,
)

# Initialisation du client Groq avec gestion de la clé API
# Vous pouvez coller votre clé ici ou utiliser les Secrets Streamlit
API_KEY = st.sidebar.text_input("Clé API Groq", type="password")


def generer_prompt_ia(idee_de_base, niveau, domaine, modele):
    if not API_KEY:
    
        return "Veuillez entrer votre clé API Groq dans la barre latérale pour commencer."

    client = Groq(api_key=API_KEY)

    # Instructions système
    system_instruction = (
        "Tu es un ingénieur de prompt expert. Ton rôle est de transformer une idée simple "
        "en un prompt parfait et structuré pour une autre IA. "
        f"Adapte la complexité pour un utilisateur de niveau : {niveau}. "
        f"Le domaine cible est : {domaine}. "
        "Retourne UNIQUEMENT le prompt généré final prêt à être copié-collé, sans introductions, "
        "sans explications, sans politesses ni bavardages."
    )

    # Consignes selon le niveau
    prompt_final = f"""Idée de base de l'utilisateur : "{idee_de_base}"

Consignes de structuration à appliquer :
1. Si le niveau est 'Débutant' : Donne un prompt clair, direct, avec un rôle simple et un format de réponse balisé.
2. Si le niveau est 'Intermédiaire' : Ajoute du contexte détaillé, des contraintes négatives (ce qu'il ne faut pas faire), et une méthode étape par étape.
3. Si le niveau est 'Professionnel' : Crée un prompt d'ingénierie avancé. Utilise la technique du Few-shot prompting si nécessaire. Remplace impérativement les éléments clés ou contextuels de la demande par des variables claires entre crochets (ex: [ton_visé], [public_cible], [format_attendu]) pour que l'utilisateur n'ait plus qu'à les remplir. Inclus aussi des critères d'évaluation de la réponse."""

    try:
        # Appel à l'API Cloud ultra-rapide de Groq
        completion = client.chat.completions.create(
            model=modele,
            messages=[
                {"role": "system", "content": system_instruction},
                {"role": "user", "content": prompt_final},
            ],
            temperature=0.3,
        )
        return completion.choices[0].message.content
    except Exception as e:
        return f"Erreur lors de l'appel à l'API : {str(e)}"


# Interface Utilisateur
st.title("📝 Générateur de Prompts Experts")
st.subheader("Transformez vos idées en instructions IA sur-mesure")

# Formulaire adapté au mobile
domaine = st.selectbox(
    "Domaine d'application",
    [
        "Rédaction / SEO",
        "Développement Code",
        "Marketing / Vente",
        "Design / Image",
        "Général",
    ],
)

# st.radio est plus simple à utiliser au pouce sur Android qu'un slider
niveau = st.radio(
    "Niveau de complexité du prompt",
    options=["Débutant", "Intermédiaire", "Professionnel"],
    horizontal=True,
)

# Sélection dynamique du modèle cloud Llama 3
modele_selectionne = st.selectbox(
    "Modèle de réflexion",
    ["llama3-8b-8192", "llama3-70b-8192"],
    index=0,
    help="Le modèle 70b est plus intelligent mais un peu plus lent.",
)

idee = st.text_area(
    "Que voulez-vous demander à l'IA ? (Ex: Écrire un email de relance)",
    height=100,
)

if st.button("Générer le Prompt Parfait ✨"):
    if not idee.strip():
        st.warning("Veuillez saisir une idée de base.")
    elif not API_KEY:
        st.error(
            "Veuillez ajouter votre clé API Groq dans le menu à gauche pour lancer la génération."
        )
    else:
        with st.spinner("L'IA analyse votre demande..."):
            resultat = generer_prompt_ia(
                idee, niveau, domaine, modele_selectionne
            )

        st.success("Voici votre prompt optimisé :")

        # Zone de texte et bouton de copie natif de Streamlit
        st.code(resultat, language="markdown")

        # Bouton d'exportation de fichier pour Android
        st.download_button(
            label="Télécharger le prompt (.txt) 💾",
            data=resultat,
            file_name="prompt_expert.txt",
            mime="text/plain",
        )
