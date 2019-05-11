## Steps
1. Pre-test refactor for legacy code: Sprout Method, Sprout Class, Wrap Method, Wrap Class
1. Write test: Arrange, Act, Assert
1. Write code
1. Refactor code
    <table class="data_table">
      <tr>
        <th>Smell</th>
        <th>Refactoring</th>
      </tr>
      <tr>
        <td>Large class</td>
        <td>
          Extract Class<br/>
          Apply Single Responsibility
        </td>
      </tr>
      <tr>
        <td>Long method</td>
        <td>
          Extract Method<br/>
          Make Composed Method
        </td>
      </tr>
      <tr>
        <td>Code not self-explanatory</td>
        <td>
          Rename<br/>
          Make Composed Method<br/>
          Apply Ubiquitous Language<br/>
          Apply Single Responsibility
        </td>
      </tr>
      <tr>
        <td>Duplication</td>
        <td>
          Extract Method<br/>
          Extract Class
        </td>
      </tr>
    </table>
1. Refactor test
    <table class="data_table">
      <tr>
        <th>Smell</th>
        <th>Refactoring</th>
      </tr>
      <tr>
        <td>Test method name says "what", not "why"</td>
        <td>Rename to communicate "why"</td>
      </tr>
      <tr>
        <td>Multiple asserts in test method</td>
        <td>1 assert per test method</td>
      </tr>
      <tr>
        <td>Long data setup</td>
        <td>Create Test Data Builders</td>
      </tr>
      <tr>
        <td>Complicated setup of collaborators</td>
        <td>Use mocks</td>
      </tr>
      <tr>
        <td>Fragile shared fixtures</td>
        <td>No shared fixtures between test classes</td>
      </tr>
    </table>

### References
- [Refactoring](http://www.amazon.com/dp/0201485672)
- [Test Driven Development](http://www.amazon.com/dp/0321146530)
- [Domain-Driven Design](http://www.amazon.com/dp/0321125215)
- [Working Effectively with Legacy Code](http://www.amazon.com/dp/0131177052)
- [xUnit Test Patterns](http://www.amazon.com/dp/0131495054)

## Model the Domain

### Object Categories
- People: Actor, Role
- Places: Place, Outer Place
- Things: Item, Specific Item, Assembly, Part, Container, Content, Group, Member
- Events: Transaction, Composite Transaction, Line Item, Follow-up Transaction

### Object Collaboration Patterns
- Generic - Specific
  - Actor - Role
  - Item - Specific Item
  - Composite Transaction - Line Item
- Whole - Part
  - Container - Content
  - Assembly - Part
  - Group - Member
  - Outer Place - Place
- Transaction - Specific
  - Transaction - Role
  - Transaction - Specific Item
  - Transaction - Place
  - Follow-up Transaction - Transaction
  - Line Item - Specific Item
  
### References
- [Modeling on the Right Side of the Brain by Nicholas Henry](https://www.youtube.com/watch?v=ABIvpz50cKU)
- [Streamlined Object Modeling](http://www.amazon.com/dp/0130668397)

## Refactoring Legacy Code
1. Write regression test
    - Feed in input, have code generate output for assertions
    - Test all conditional branches
    - Test edge cases
    - Minimize number of tests
1. Refactor code
    - Extract class, makes method extraction easier, because shared state is in member variables
    - Extract methods
    - Remove "chart junk"
    - Seek regularity in code. Make moves to make code more regular.

### References
- [Therapeutic Refactoring by Katrina Owen](http://kytrinyx.com/presentations/therapeutic-refactoring)

## What and How to Test
<table class="data_table">
  <tr>
    <th rowspan="2">Message</th>
    <th colspan="2">Type</th>
  </tr>
  <tr>
    <th>Query</th>
    <th>Command</th>
  </tr>
  <tr>
    <td>Incoming</td>
    <td>Assert return value</td>
    <td>Assert public side effects</td>
  </tr>
  <tr>
    <td>Sent to Self</td>
    <td>Don't test</td>
    <td>Don't test</td>
  </tr>
  <tr>
    <td>Outgoing</td>
    <td>Don't test</td>
    <td>Use mock</td>
  </tr>
</table>

### References
- [The Magic Tricks of Testing by Sandi Metz](http://www.youtube.com/watch?v=URSWYvyc42M)

## 5 Rules
- 100 lines per class
- 5 lines per method
- 4 parameters per method (each hash parameter counts as 1)
- 1 instance variable per rails view
- 2 class names per rails controller action (business, presenter)

### References
- [Rules by Sandi Metz](http://www.youtube.com/watch?v=npOGOmkxuio)
