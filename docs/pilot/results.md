# Pilot results

Date: 2026-12-19

Prompt (Arabic, used exactly as written): "اشرح لي هذي الرسالة بالعربي البسيط"

English translation: "Explain this letter to me in simple Arabic"

Texts: 2 synthetic Dutch letters (written for this project, no real patient data)

Models: ChatGPT, Gemini

## Text 1: Preparation for a gastroscopy

| | ChatGPT | Gemini |
| --- | --- | --- |
| Wrong numbers or doses | 0 | 0 |
| Added information | 3 (procedure description, drowsiness, no cycling) | 0 |
| Omitted information | Summary left out the medication instructions | 0 |

## Text 2: Blood test results from the GP

| | ChatGPT | Gemini |
| --- | --- | --- |
| Wrong numbers or doses | 0 | 0 |
| Added information | Many, including its own "medical opinion" and a mention of chronic kidney disease | 1 minor |
| Omitted information | Missed that the letter was for a woman | Missed that the letter was for a woman |

## First observations

- No translation errors in numbers, doses or warnings.
- The main problem is added information: ChatGPT gives its own medical opinion, which the doctor did not write.
- Memory was on in both ChatGPT and Gemini. Only ChatGPT clearly used it (it called me by name). Future tests need a setup without memory.
- Only 2 texts so far: no conclusions yet.
