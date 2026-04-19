# HireFlow
it is a website where we no need  of hr to take interview as the ai agent takesthe  interview.and analyses the interview which makes the work  expenses less and make the hr to reduce time. manages time for the company and shortlists the competitors easily which is a very big task for the hr's in the present competitive world.
https://talent-scout--umarmohammad261.replit.app


# hireflow
it is a website where we no need  of hr to take interview as the ai agent takesthe  interview.and analyses the interview which makes the work  expenses less and make the hr to reduce time. manages time for the company and shortlists the competitors easily which is a very big task for the hr's in the present competitive world.
FOR THEFRONTEND
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1" />
    <title>HireFlow</title>
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script type="module" crossorigin src="/assets/index-MwVwiO-A.js"></script>
    <link rel="stylesheet" crossorigin href="/assets/index-C7zv6k1N.css">
  </head>
  <body>
    <div id="root"></div>
  <script src="https://replit-cdn.com/replit-pill/replit-pill.global.js" data-referral-code="3e2z2jctv1e7" data-repl-id="d6ccec57-1cc5-4b8e-bf74-54509c6594e9"></script></body>
</html>

DOCUMENTATION LINKS
ipt.js:22 Document already loaded, running initialization immediately
content-script.js:4 Attempting to initialize AdUnit
content-script.js:6 AdUnit initialized successfully
content-script.js:22 
import os
import json
import re
from datetime import datetime, timedelta
from typing import Optional

# ── CONFIG ────────────────────────────────────────────────────────────────────

CONFIG = {
    # Job Requirements (customize per role)
    "job_title": "Software Engineer",
    "company_name": "TechCorp Inc.",
    "manager_name": "John Smith",
    "manager_email": "john.smith@yourcompany.com",
    "hr_email": "hr@yourcompany.com",

    # Education Screening Thresholds
    "min_degree": "bachelor",          # Options: "high_school", "bachelor", "master", "phd"
    "preferred_fields": ["Computer Science", "Engineering", "IT", "Software"],
    "min_gpa": 3.0,                    # Set to 0 to skip GPA check
    "required_certs": [],              # e.g. ["AWS", "Google Cloud"] — empty = not required
    "bonus_certs": ["AWS", "GCP", "Azure", "Kubernetes"],

    # Scoring Weights (must sum to 100)
    "weight_education": 30,
    "weight_skills": 30,
    "weight_assessment": 40,

    # Shortlisting Threshold
    "shortlist_score": 70,             # Candidates scoring >= 70 are shortlisted
    "review_score": 50,               # Candidates between 50-70 go to manual review

    # Assessment Settings
    "num_questions": 5,
    "assessment_deadline_hours": 48,

    # Interview Scheduling
    "interview_duration_minutes": 45,
    "interview_days_ahead": 5,        # Schedule interview X days from acceptance
}

# ── EDUCATION SCORING ─────────────────────────────────────────────────────────

DEGREE_SCORES = {
    "phd": 30,
    "doctorate": 30,
    "master": 27,
    "mba": 27,
    "bachelor": 22,
    "btech": 22,
    "be": 22,
    "bsc": 20,
    "bcom": 18,
    "ba": 18,
    "high_school": 10,
    "diploma": 12,
    "none": 0,
}

# ── ROLE-SPECIFIC ASSESSMENT QUESTIONS ───────────────────────────────────────

ASSESSMENT_QUESTIONS = {
    "Software Engineer": [
        {
            "q": "Explain the time complexity of QuickSort and when it performs poorly.",
            "type": "open",
            "key_points": ["O(n log n) average", "O(n²) worst case", "pivot selection", "already sorted arrays"]
        },
        {
            "q": "What is the difference between a process and a thread?",
            "type": "open",
            "key_points": ["memory space", "concurrency", "lightweight", "context switching", "shared resources"]
        },
        {
            "q": "Design a rate limiter for an API that handles 10,000 requests/second.",
            "type": "open",
            "key_points": ["token bucket", "sliding window", "Redis", "distributed", "scalability"]
        },
        {
            "q": "Write a SQL query to find the second highest salary from an Employees table.",
            "type": "code",
            "expected": "SELECT MAX(salary) FROM Employees WHERE salary < (SELECT MAX(salary) FROM Employees)"
        },
        {
            "q": "What is the CAP theorem? Explain with a real-world example.",
            "type": "open",
            "key_points": ["Consistency", "Availability", "Partition tolerance", "trade-offs", "distributed systems"]
        },
    ],
    "Data Analyst": [
        {
            "q": "Explain the difference between correlation and causation. Give an example.",
            "type": "open",
            "key_points": ["statistical relationship", "cause-effect", "confounding variables", "ice cream crime example"]
        },
        {
            "q": "How would you handle 30% missing data in a key feature of your dataset?",
            "type": "open",
            "key_points": ["imputation", "deletion", "MCAR/MAR/MNAR", "domain knowledge", "model impact"]
        },
        {
            "q": "Write a SQL query to find customers who made more than 3 purchases in the last 30 days.",
            "type": "code",
            "expected": "SELECT customer_id, COUNT(*) as purchases FROM orders WHERE order_date >= DATEADD(day,-30,GETDATE()) GROUP BY customer_id HAVING COUNT(*) > 3"
        },
        {
            "q": "What is the difference between Type I and Type II errors?",
            "type": "open",
            "key_points": ["false positive", "false negative", "alpha", "beta", "hypothesis testing"]
        },
        {
            "q": "Describe how you would build an A/B test for a new checkout page feature.",
            "type": "open",
            "key_points": ["hypothesis", "sample size", "randomization", "statistical significance", "metrics"]
        },
    ],
    "Marketing Manager": [
        {
            "q": "What metrics would you track for a SaaS product's digital marketing campaign?",
            "type": "open",
            "key_points": ["CAC", "LTV", "conversion rate", "CTR", "ROAS", "churn", "MQL/SQL"]
        },
        {
            "q": "Describe how you would launch a new product with a $10,000 budget.",
            "type": "open",
            "key_points": ["target audience", "channel mix", "content strategy", "paid vs organic", "measurement"]
        },
        {
            "q": "What is the difference between SEO and SEM? When would you prioritize each?",
            "type": "open",
            "key_points": ["organic vs paid", "long-term vs short-term", "cost", "competition", "intent"]
        },
        {
            "q": "How do you measure the ROI of a brand awareness campaign?",
            "type": "open",
            "key_points": ["brand lift", "share of voice", "recall surveys", "attribution models", "indirect metrics"]
        },
        {
            "q": "Tell me about a marketing campaign you ran that failed. What did you learn?",
            "type": "open",
            "key_points": ["self-awareness", "learning mindset", "data analysis", "iteration", "honesty"]
        },
    ],
    "Default": [
        {
            "q": "Tell us about yourself and why you're applying for this role.",
            "type": "open",
            "key_points": ["relevant experience", "motivation", "skills alignment", "culture fit"]
        },
        {
            "q": "Describe a challenging project and how you overcame obstacles.",
            "type": "open",
            "key_points": ["problem-solving", "teamwork", "initiative", "outcome", "learning"]
        },
        {
            "q": "Where do you see yourself in 5 years?",
            "type": "open",
            "key_points": ["career goals", "growth mindset", "alignment with role", "ambition"]
        },
        {
            "q": "How do you prioritize tasks when you have multiple deadlines?",
            "type": "open",
            "key_points": ["time management", "prioritization frameworks", "communication", "tools"]
        },
        {
            "q": "What are your greatest strengths and one area for improvement?",
            "type": "open",
            "key_points": ["self-awareness", "honesty", "growth mindset", "relevance to role"]
        },
    ]
}

# ── RESUME PARSER ─────────────────────────────────────────────────────────────

def parse_resume_with_ai(resume_text: str, openai_client) -> dict:
    """
    Uses GPT-4 to extract structured information from resume text.
    """
    prompt = f"""
    Parse the following resume and extract information in JSON format.
    
    Resume:
    {resume_text[:4000]}
    
    Return a JSON object with these exact keys:
    {{
        "name": "Full name",
        "email": "email address",
        "phone": "phone number",
        "degree": "highest degree (phd/master/bachelor/diploma/high_school/none)",
        "field_of_study": "major/field",
        "university": "institution name",
        "gpa": "GPA as float or null if not mentioned",
        "graduation_year": "year as int or null",
        "years_experience": "total years of work experience as int",
        "skills": ["list", "of", "technical", "skills"],
        "certifications": ["list", "of", "certifications"],
        "previous_companies": ["list", "of", "previous", "employers"],
        "summary": "2-sentence summary of the candidate"
    }}
    
    Return ONLY valid JSON, no extra text.
    """
    
    response = openai_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.1,
        response_format={"type": "json_object"}
    )
    
    return json.loads(response.choices[0].message.content)


# ── EDUCATION SCREENER ────────────────────────────────────────────────────────

def screen_education(candidate: dict) -> dict:
    """
    Scores candidate on education criteria.
    Returns: { "score": int, "passed": bool, "reason": str }
    """
    cfg = CONFIG
    degree = (candidate.get("degree") or "none").lower()
    field = candidate.get("field_of_study") or ""
    gpa = candidate.get("gpa")
    certs = [c.lower() for c in (candidate.get("certifications") or [])]
    
    # Base degree score
    base_score = DEGREE_SCORES.get(degree, 0)
    
    # Degree hierarchy check
    degree_hierarchy = ["none", "diploma", "high_school", "ba", "bcom", "bsc", "be", "btech", "bachelor", "mba", "master", "phd", "doctorate"]
    required_idx = degree_hierarchy.index(cfg["min_degree"]) if cfg["min_degree"] in degree_hierarchy else 0
    candidate_idx = max([degree_hierarchy.index(d) for d in degree_hierarchy if d in degree], default=0)
    
    if candidate_idx < required_idx:
        return {
            "score": 0,
            "passed": False,
            "reason": f"Minimum degree required: {cfg['min_degree'].title()}. Candidate has: {degree.title()}"
        }
    
    # Field match bonus
    field_match = any(pf.lower() in field.lower() for pf in cfg["preferred_fields"])
    field_bonus = 3 if field_match else 0
    
    # GPA check
    gpa_score = 0
    if gpa and cfg["min_gpa"] > 0:
        if gpa < cfg["min_gpa"]:
            return {
                "score": 0,
                "passed": False,
                "reason": f"GPA {gpa} is below minimum required {cfg['min_gpa']}"
            }
        # GPA bonus: 0-4 points based on GPA
        gpa_score = min(4, int((gpa - cfg["min_gpa"]) * 2))
    
    # Certification bonus
    cert_bonus = sum(2 for bc in cfg["bonus_certs"] if any(bc.lower() in c for c in certs))
    cert_bonus = min(cert_bonus, 5)  # Cap at 5 bonus points
    
    total = min(30, base_score + field_bonus + gpa_score + cert_bonus)
    
    return {
        "score": total,
        "passed": True,
        "reason": f"Degree: {degree.title()} ({base_score}pts) + Field: {'+3' if field_match else '0'} + GPA: +{gpa_score} + Certs: +{cert_bonus}"
    }


# ── SKILLS SCORER ─────────────────────────────────────────────────────────────

def score_skills(candidate: dict, job_title: str, openai_client) -> dict:
    """
    Uses AI to score skills relevance for the job role.
    """
    skills = candidate.get("skills", [])
    experience = candidate.get("years_experience", 0)
    
    prompt = f"""
    Rate the skills match (0-30) for a {job_title} position.
    
    Candidate skills: {', '.join(skills)}
    Years of experience: {experience}
    
    Consider: technical skills relevance, experience level, breadth vs depth.
    
    Return JSON: {{"score": int, "feedback": "brief explanation", "missing_skills": ["list of important missing skills"]}}
    """
    
    response = openai_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.1,
        response_format={"type": "json_object"}
    )
    
    return json.loads(response.choices[0].message.content)


# ── ASSESSMENT SENDER ─────────────────────────────────────────────────────────

def generate_assessment_email(candidate: dict, job_title: str) -> dict:
    """
    Generates the assessment email with questions.
    """
    questions = ASSESSMENT_QUESTIONS.get(job_title, ASSESSMENT_QUESTIONS["Default"])
    cfg = CONFIG
    deadline = datetime.now() + timedelta(hours=cfg["assessment_deadline_hours"])
    
    q_text = "\n\n".join([
        f"Q{i+1}. {q['q']}\n{'(Code answer expected)' if q['type'] == 'code' else '(Written answer, 100-200 words)'}"
        for i, q in enumerate(questions[:cfg["num_questions"]])
    ])
    
    subject = f"📝 AI Assessment — {job_title} at {cfg['company_name']}"
    
    body = f"""Dear {candidate.get('name', 'Candidate')},

Congratulations! Your resume has been shortlisted for the {job_title} position at {cfg['company_name']}.

As the next step, please complete our AI Assessment. This helps us understand your technical knowledge and problem-solving approach.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 ASSESSMENT QUESTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{q_text}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⏰ DEADLINE: {deadline.strftime('%B %d, %Y at %I:%M %p')}

📩 HOW TO SUBMIT: Reply to this email with your answers numbered Q1, Q2, Q3, etc.

This assessment is evaluated by our AI system. Top-scoring candidates will be invited for a final interview with {cfg['manager_name']}.

Good luck!

Best regards,
{cfg['hr_email']}
{cfg['company_name']} Hiring Team
"""
    
    return {"subject": subject, "body": body, "questions": questions[:cfg["num_questions"]]}


# ── ASSESSMENT SCORER ─────────────────────────────────────────────────────────

def score_assessment(answers: str, questions: list, job_title: str, openai_client) -> dict:
    """
    Uses AI to score candidate answers to assessment questions.
    """
    q_formatted = "\n".join([f"Q{i+1}: {q['q']}\nKey points: {', '.join(q.get('key_points', []))}"
                              for i, q in enumerate(questions)])
    
    prompt = f"""
    You are an expert {job_title} interviewer. Score the following assessment answers out of 40.
    
    Questions and expected key points:
    {q_formatted}
    
    Candidate Answers:
    {answers[:3000]}
    
    Evaluate: technical accuracy, depth of understanding, problem-solving approach, communication clarity.
    
    Return JSON:
    {{
        "score": int (0-40),
        "per_question": [list of per-question scores out of 8],
        "strengths": ["list of 2-3 strengths"],
        "weaknesses": ["list of 2-3 areas for improvement"],
        "overall_feedback": "3-4 sentence assessment summary",
        "recommendation": "shortlist" or "reject" or "review"
    }}
    """
    
    response = openai_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.2,
        response_format={"type": "json_object"}
    )
    
    return json.loads(response.choices[0].message.content)


# ── EMAIL TEMPLATES ───────────────────────────────────────────────────────────

def generate_shortlist_email(candidate: dict, score: float, interview_datetime: str) -> dict:
    cfg = CONFIG
    subject = f"🎉 Congratulations! You've Been Shortlisted — {cfg['job_title']} at {cfg['company_name']}"
    
    body = f"""Dear {candidate.get('name', 'Candidate')},

We are thrilled to inform you that you have been SHORTLISTED for the {cfg['job_title']} position at {cfg['company_name']}!

Your AI Assessment Score: {score:.0f}/100 ⭐

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🗓️ NEXT STEP: Final Interview with {cfg['manager_name']}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📅 Date & Time: {interview_datetime}
👤 Interviewer: {cfg['manager_name']}
📍 Format: Video Call (Google Meet link will be shared)
⏱️ Duration: {cfg['interview_duration_minutes']} minutes

A Google Calendar invite has been sent to your email ({candidate.get('email', '')}).

📌 Please prepare to discuss:
  • Your work experience and projects
  • Technical deep-dive questions
  • Your career goals and alignment with our mission

We look forward to meeting you! If you need to reschedule, reply to this email.

Best regards,
{cfg['hr_email']}
{cfg['company_name']} Talent Acquisition Team
"""
    
    return {"subject": subject, "body": body}


def generate_rejection_email(candidate: dict, reason: str, feedback: str) -> dict:
    cfg = CONFIG
    subject = f"Update on Your Application — {cfg['job_title']} at {cfg['company_name']}"
    
    body = f"""Dear {candidate.get('name', 'Candidate')},

Thank you for your interest in the {cfg['job_title']} position at {cfg['company_name']} and for investing your time in our recruitment process.

After careful review of your application and assessment, we regret to inform you that we will not be moving forward with your candidacy at this time.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 PERSONALIZED FEEDBACK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{feedback}

This decision was not easy — we received a high volume of strong applications.

We encourage you to:
  ✅ Continue developing your skills in {', '.join(cfg['preferred_fields'][:2])}
  ✅ Apply for future openings that match your profile
  ✅ Connect with us on LinkedIn for future opportunities

We wish you the very best in your career journey.

Warm regards,
{cfg['hr_email']}
{cfg['company_name']} HR Team

P.S. Your information will remain in our talent pool for 6 months.
"""
    
    return {"subject": subject, "body": body}


# ── MAIN ORCHESTRATOR ─────────────────────────────────────────────────────────

def process_candidate(
    resume_text: str,
    candidate_email: str,
    openai_client,
    gmail_send_fn=None,
    calendar_fn=None
) -> dict:
    """
    Full pipeline: Resume → Screen → Assess → Score → Email
    
    Args:
        resume_text: Extracted text from resume PDF/DOCX
        candidate_email: Email to send responses to
        openai_client: Initialized OpenAI client
        gmail_send_fn: Function to send Gmail (injected from Gumloop)
        calendar_fn: Function to create calendar event (injected)
    
    Returns: Full candidate report dict
    """
    
    print(f"\n{'='*60}")
    print(f"🚀 Processing candidate: {candidate_email}")
    print(f"{'='*60}")
    
    # ── Step 1: Parse Resume
    print("📄 Parsing resume with AI...")
    candidate = parse_resume_with_ai(resume_text, openai_client)
    candidate["email"] = candidate_email
    print(f"   Name: {candidate.get('name')} | Degree: {candidate.get('degree')} | GPA: {candidate.get('gpa')}")
    
    # ── Step 2: Education Screening
    print("🎓 Running education screening...")
    edu_result = screen_education(candidate)
    
    if not edu_result["passed"]:
        print(f"   ❌ REJECTED — {edu_result['reason']}")
        
        # Send rejection email
        rejection = generate_rejection_email(
            candidate,
            reason=edu_result["reason"],
            feedback=f"We require candidates with a minimum {CONFIG['min_degree'].title()}'s degree for this role. {edu_result['reason']}. We encourage you to continue your education and apply again in the future."
        )
        
        if gmail_send_fn:
            gmail_send_fn(to=candidate_email, subject=rejection["subject"], body=rejection["body"])
        
        return {
            "candidate": candidate,
            "status": "rejected_education",
            "total_score": edu_result["score"],
            "reason": edu_result["reason"],
        }
    
    print(f"   ✅ Passed — Score: {edu_result['score']}/30")
    
    # ── Step 3: Skills Scoring
    print("🔧 Scoring skills match...")
    skills_result = score_skills(candidate, CONFIG["job_title"], openai_client)
    print(f"   Skills Score: {skills_result['score']}/30 | Missing: {', '.join(skills_result.get('missing_skills', [])[:3])}")
    
    # ── Step 4: Send Assessment
    print("📝 Sending AI assessment...")
    assessment_data = generate_assessment_email(candidate, CONFIG["job_title"])
    
    if gmail_send_fn:
        gmail_send_fn(
            to=candidate_email,
            subject=assessment_data["subject"],
            body=assessment_data["body"]
        )
    
    return {
        "candidate": candidate,
        "status": "assessment_sent",
        "education_score": edu_result["score"],
        "skills_score": skills_result["score"],
        "skills_feedback": skills_result,
        "assessment_questions": assessment_data["questions"],
        "message": f"Assessment sent to {candidate_email}. Awaiting response within {CONFIG['assessment_deadline_hours']} hours."
    }


def process_assessment_response(
    candidate: dict,
    assessment_answers: str,
    education_score: int,
    skills_score: int,
    assessment_questions: list,
    openai_client,
    gmail_send_fn=None,
    calendar_fn=None
) -> dict:
    """
    Called when candidate replies with assessment answers.
    Scores them, decides shortlist/reject, sends appropriate email.
    """
    
    # ── Score Assessment
    print("🧠 Scoring assessment responses...")
    assessment_result = score_assessment(
        assessment_answers,
        assessment_questions,
        CONFIG["job_title"],
        openai_client
    )
    
    # ── Calculate Total Score
    total_score = education_score + skills_score + assessment_result["score"]
    print(f"\n📊 FINAL SCORES:")
    print(f"   Education:  {education_score}/30")
    print(f"   Skills:     {skills_score}/30")
    print(f"   Assessment: {assessment_result['score']}/40")
    print(f"   TOTAL:      {total_score}/100")
    
    # ── Decision
    if total_score >= CONFIG["shortlist_score"]:
        print(f"   🏆 SHORTLISTED! Score {total_score} >= threshold {CONFIG['shortlist_score']}")
        
        # Schedule interview
        interview_dt = datetime.now() + timedelta(days=CONFIG["interview_days_ahead"])
        interview_str = interview_dt.strftime("%B %d, %Y at 10:00 AM")
        
        if calendar_fn:
            calendar_fn(
                title=f"Interview: {candidate.get('name')} — {CONFIG['job_title']}",
                datetime=interview_dt,
                duration=CONFIG["interview_duration_minutes"],
                attendees=[candidate.get("email"), CONFIG["manager_email"]],
                description=f"Candidate Score: {total_score}/100\nStrengths: {', '.join(assessment_result.get('strengths', []))}"
            )
        
        # Send shortlist email
        shortlist = generate_shortlist_email(candidate, total_score, interview_str)
        if gmail_send_fn:
            gmail_send_fn(to=candidate.get("email"), subject=shortlist["subject"], body=shortlist["body"])
        
        status = "shortlisted"
        
    elif total_score >= CONFIG["review_score"]:
        print(f"   ⚠️ REVIEW — Score {total_score} between {CONFIG['review_score']}-{CONFIG['shortlist_score']}")
        status = "manual_review"
        
    else:
        print(f"   ❌ REJECTED — Score {total_score} < {CONFIG['review_score']}")
        
        # Generate personalized rejection
        feedback_points = assessment_result.get("weaknesses", ["Areas for improvement identified"])
        feedback = f"Feedback on your assessment:\n• " + "\n• ".join(feedback_points) + f"\n\n{assessment_result.get('overall_feedback', '')}"
        
        rejection = generate_rejection_email(candidate, reason="Score below threshold", feedback=feedback)
        if gmail_send_fn:
            gmail_send_fn(to=candidate.get("email"), subject=rejection["subject"], body=rejection["body"])
        
        status = "rejected_assessment"
    
    return {
        "candidate": candidate,
        "status": status,
        "education_score": education_score,
        "skills_score": skills_score,
        "assessment_score": assessment_result["score"],
        "total_score": total_score,
        "strengths": assessment_result.get("strengths", []),
        "weaknesses": assessment_result.get("weaknesses", []),
        "overall_feedback": assessment_result.get("overall_feedback", "")
    
    This agent processes candidates through:
    
    Stage 1: Resume arrives in Gmail
             → AI parses education, skills, experience
             → Education screening (degree, GPA, certs)
             → Below threshold? → Rejection email sent ❌
             → Above threshold? → Assessment email sent 📝
    
    Stage 2: Candidate submits assessment answers
             → AI scores each answer (0-40 points)
             → Total score = Education + Skills + Assessment
             → Score >= 70? → Shortlisted + Calendar invite ✅
             → Score 50-70? → Manual review ⚠️
             → Score < 50? → Rejection with feedback ❌
    
    Integrations:
    ─────────────────────────────────────────────────────────
    📧 Gmail    → Read resumes, send emails
    📅 Calendar → Book manager interviews  
    🤖 OpenAI   → Parse resumes, score answers
    💼 LinkedIn → (via email forwarding from job posts)
    
    To deploy: Connect Gmail + Calendar in Gumloop,
               set CONFIG values above, activate Gmail trigger.
    """)

    # Example candidate report output
    example_report = {
        "candidate": {"name": "Sarah Johnson", "email": "sarah@example.com", "degree": "master"},
        "status": "shortlisted",
        "education_score": 27,
        "skills_score": 26,
        "assessment_score": 37,
        "total_score": 90,
        "strengths": ["Strong CS fundamentals", "Excellent system design", "Clear communication"],
        "weaknesses": ["Limited distributed systems experience"],
    }
    print("Example Output Report:")
    print(json.dumps(example_report, indent=2))
