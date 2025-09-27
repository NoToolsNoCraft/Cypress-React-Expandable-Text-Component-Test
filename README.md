# Cypress React Expandable Text Component Test

This Cypress test suite validates the behavior of the ExpandableText component, which conditionally truncates text longer than 255 characters and allows users to toggle between expanded and collapsed views. The tests confirm that short text is displayed in full, long text is truncated with a “Show More” button, and that the toggle functionality works correctly for expanding and collapsing content.

This ensures the component provides a consistent and user-friendly experience for handling lengthy text blocks.


## React Expandable Text Component



```bash
import { useState } from "react";

const ExpandableText = ({ text }: { text: string }) => {
  const limit = 255;
  const [isExpanded, setExpanded] = useState(false);

  if (text.length <= limit) return <article>{text}</article>;

  return (
    <div>
      {isExpanded ? (
        <article>{text}</article>
      ) : (
        <article>{text.substring(0, limit)}...</article>
      )}
      <button onClick={() => setExpanded(!isExpanded)}>
        {isExpanded ? "Show Less" : "Show More"}
      </button>
    </div>
  );
};

export default ExpandableText;
```


## Cypress Component Test



```bash
import { mount } from "cypress/react";
import ExpandableText from "../../src/components/ExpandableText";

describe("ExpandableText Component", () => {
  const shortText = "This is a short text.";
  const longText = "A".repeat(300); // 300 characters, > 255

  it("renders full text when text is short enough", () => {
    mount(<ExpandableText text={shortText} />);
    cy.get("article").should("contain.text", shortText);
    cy.get("button").should("not.exist");
  });

  it("renders truncated text when text exceeds limit", () => {
    mount(<ExpandableText text={longText} />);
    cy.get("article").should("contain.text", longText.substring(0, 255));
    cy.get("article").should("contain.text", "...");
    cy.get("button").should("contain.text", "Show More");
  });

  it("expands to show full text when 'Show More' is clicked", () => {
    mount(<ExpandableText text={longText} />);
    cy.contains("Show More").click();
    cy.get("article").should("contain.text", longText);
    cy.get("button").should("contain.text", "Show Less");
  });

  it("collapses back to truncated text when 'Show Less' is clicked", () => {
    mount(<ExpandableText text={longText} />);
    cy.contains("Show More").click();
    cy.contains("Show Less").click();
    cy.get("article").should("contain.text", longText.substring(0, 255));
    cy.get("article").should("contain.text", "...");
    cy.get("button").should("contain.text", "Show More");
  });
});

```

![Screenshot of Label Component](Screenshot%202025-09-27%20164020.png)

| Criteria                  | Justification                                                                                                                                                                                                               |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Isolation**             | The component is tested independently with short and long text inputs, ensuring behavior validation without external dependencies.                                                                                          |
| **Mocking Quality**       | No external mocking is required; test scenarios are controlled purely by the input text length, providing simple and predictable outcomes.                                                                                  |
| **Coverage**              | Covers all essential scenarios: <br>1) Short text (≤ 255 chars, no button) <br>2) Long text truncated (with “Show More”) <br>3) Expanded full text <br>4) Collapsed back to truncated text.                                 |
| **Readability**           | Each test case has a descriptive name clearly reflecting the scenario (short text, truncated text, expand, collapse), making the suite easy to read and maintain.                                                           |
| **Clarity of Assertions** | Assertions directly validate visible text and button labels, ensuring the test aligns with user-facing behavior (truncated vs. full content, “Show More” / “Show Less” states) without over-testing implementation details. |
