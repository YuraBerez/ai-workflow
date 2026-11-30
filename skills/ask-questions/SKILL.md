---
name: ask-questions
description: Ask the user open questions step by step in the chat with the AskUserQuestion tool - a maximum of four questions in each call, the recommended option first, in the language of the user - and then write the answers into the source document. Use it each time that work has open questions for the user - questions of a spec, a design proposal, a plan, a review or an agent report - and when the user asks you to ask the questions in the chat, step by step, or one by one. Do not use it for a question that you can answer from the code, the docs or a safe default.
---

# Ask questions

Ask the user the open questions in the chat, in small steps. The user selects an answer.
The user does not type an answer and does not read a long document.

## Before you ask

1. Collect the open questions from all sources: the proposal, the spec, the plan and the
   agent reports. Remove duplicates.
2. Remove each question that you can answer from the code, the docs, the git history or
   a safe default. Do the check yourself, and tell the user the result in one line.
3. Put the questions in order. Ask the questions that block work first.
4. Read the source document for each question. You must know the options, the
   recommendation and the effect of each answer.

## How to ask

- Use the AskUserQuestion tool. Put a maximum of four questions in each call. Send the
  next call only after the user answers the previous call.
- If you have more than four questions, ask them in groups, in order of the document:
  Q1–Q4, then Q5–Q8, and so on. Before the first group, tell the user in one line the
  topic and the number of questions.
- Write in the language of the user. Keep the names of code, permissions and UI texts
  as they are (`allowEditEmployees`, "Delete account").
- Start each question with its ID: `#120 Q5.` The user and the document then use the
  same ID.
- Ask about one decision in each question. A question that has two decisions is two
  questions.
- Give 2 to 4 options. Put the recommended option first, and add "(Recommended)" to its
  label. Do not add an "Other" option. The tool adds it.
- Keep each label short: 1 to 5 words.
- In the description of each option, tell what happens if the user selects it: the
  effect on the product, the work it needs (backend, migration, query), and the risk.
  Write one or two short sentences.
- Write the header chip with a maximum of 12 characters.
- Do not put a question in the reply text when you can ask it with the tool. Use text
  only for a question that has no options, for example "Send the link".

## After the answers

1. Write the answers into the source document: a section "Answers of the product
   owner", with the date, the ID, the answer and a note where the answer is different
   from the recommendation.
2. Tell the user in a short list which answers are different from the recommendation
   and what each one changes in the plan.
3. Do the work that the answers start. Do not ask again for a decision that the user
   gave.

## Rules

- Do not answer a question for the user. If the user tells you to use the
  recommendations, write "recommended answer accepted" for each question.
- Do not ask for approval of an action that the user already approved.
- An answer about production data, a firewall rule or a payment is valid only for the
  action in the question.
