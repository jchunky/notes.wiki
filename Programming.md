<div>
  <h3>Steps</h3>
  <ol>
    <li>Pre-test refactor for legacy code: Sprout Method, Sprout Class, Wrap Method, Wrap Class</li>
    <li>Write test: Arrange, Act, Assert</li>
    <li>Write code</li>
    <li>Refactor code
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
    </li>
    <li>Refactor test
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
    </li>
  </ol>
  <h4>References</h4>
  <ul>
    <li><a href="http://www.amazon.com/dp/0201485672">Refactoring</a></li>
    <li><a href="http://www.amazon.com/dp/0321146530">Test Driven Development</a></li>
    <li><a href="http://www.amazon.com/dp/0321125215">Domain-Driven Design</a></li>
    <li><a href="http://www.amazon.com/dp/0131177052">Working Effectively with Legacy Code</a></li>
    <li><a href="http://www.amazon.com/dp/0131495054">xUnit Test Patterns</a></li>
  </ul>

  <h3>Model the Domain</h3>
  <h4>Object Categories</h4>
  <ul>
    <li>People: Actor, Role</li>
    <li>Places: Place, Outer Place</li>
    <li>Things: Item, Specific Item, Assembly, Part, Container, Content, Group, Member</li>
    <li>Events: Transaction, Composite Transaction, Line Item, Follow-up Transaction</li>
  </ul>
  <h4>Object Collaboration Patterns</h4>
  <ul>
    <li>Generic - Specific
      <ul>
        <li>Actor - Role</li>
        <li>Item - Specific Item</li>
        <li>Composite Transaction - Line Item</li>
      </ul>
    </li>
    <li>Whole - Part
      <ul>
        <li>Container - Content</li>
        <li>Assembly - Part</li>
        <li>Group - Member</li>
        <li>Outer Place - Place</li>
      </ul>
    </li>
    <li>Transaction - Specific
      <ul>
        <li>Transaction - Role</li>
        <li>Transaction - Specific Item</li>
        <li>Transaction - Place</li>
        <li>Follow-up Transaction - Transaction</li>
        <li>Line Item - Specific Item</li>
      </ul>
    </li>
  </ul>
  <h4>References</h4>
  <ul>
    <li><a href="https://www.youtube.com/watch?v=ABIvpz50cKU">Modeling on the Right Side of the Brain by Nicholas Henry</a></li>
    <li><a href="http://www.amazon.com/dp/0130668397">Streamlined Object Modeling</a></li>
    <!-- <li>Get Emily's permission to publish poster</li> -->
  </ul>

  <h3>Refactoring Legacy Code</h3>
  <ol>
    <li>Write regression test
      <ul>
        <li>Feed in input, have code generate output for assertions</li>
        <li>Test all conditional branches</li>
        <li>Test edge cases</li>
        <li>Minimize number of tests</li>
      </ul>
    </li>
    <li>Refactor code
      <ul>
        <li>Extract class, makes method extraction easier, because shared state is in member variables</li>
        <li>Extract methods</li>
        <li>Remove "chart junk"</li>
        <li>Seek regularity in code. Make moves to make code more regular.</li>
      </ul>
    </li>
  </ol>
  <h4>References</h4>
  <ul>
    <li><a href="http://kytrinyx.com/presentations/therapeutic-refactoring">Therapeutic Refactoring by Katrina Owen</a></li>
  </ul>

  <h3>What and How to Test</h3>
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
  <h4>References</h4>
  <ul>
    <li><a href="http://www.youtube.com/watch?v=URSWYvyc42M">The Magic Tricks of Testing by Sandi Metz</a></li>
  </ul>

  <h3>5 Rules</h3>
  <ul>
    <li>100 lines per class</li>
    <li>5 lines per method</li>
    <li>4 parameters per method (each hash parameter counts as 1)</li>
    <li>1 instance variable per rails view</li>
    <li>2 class names per rails controller action (business, presenter)</li>
  </ul>
  <h4>References</h4>
  <ul>
    <li><a href="http://www.youtube.com/watch?v=npOGOmkxuio">Rules by Sandi Metz</a></li>
  </ul>
</div>
