# Few-Shot and Dynamic Examples

## 1.1 Few-Shot Prompting

Few-shot prompting gives a model a few examples before asking it to handle a new request. The model follows the pattern in those examples without changing its training.

It is like showing a new employee a few examples of how to classify complaints, then asking them to classify a new one.

| Complaint | Category |
|---|---|
| My payment failed | Billing |
| My package is missing | Delivery |
| I cannot log in | Account |

The notebook compares **zero-shot prompting**, where no examples are provided, with **few-shot prompting**, where complaint examples guide the classification. It also demonstrates ESG information extraction, including how an example can show the model to return “Not disclosed” when information is missing.

Few-shot prompting is useful for complaint classification, financial extraction, ESG taxonomy mapping, sentiment analysis, and consistent output formatting.

## 1.2 Dynamic Few-Shot Examples

Dynamic few-shot prompting selects examples that are most relevant to each new request instead of using the same examples every time.

It is like choosing probability practice questions when studying probability and derivative questions when studying calculus.

### Architecture

The system compares a user query with an example database, retrieves relevant examples, and includes them with the query in a prompt for the model.

![Dynamic few-shot architecture](<few-shot diagram.png>)

The notebook demonstrates selecting examples using keyword overlap and TF-IDF similarity, then adding the selected examples to a prompt. The example database is ranked by relevance before selection.

Dynamic examples are useful for enterprise classification, domain-specific extraction, personalized assistants, large label sets, and adaptive prompting.

**Important:** Retrieve examples only from approved training data. Including evaluation examples in the retrieval pool can cause data leakage.

Production use
- Enterprise classification systems
- Domain-specific extraction
- Personalized assistants
- Large label taxonomies
- Adaptive prompting systems