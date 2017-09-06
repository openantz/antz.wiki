# Under Construction!!!

A JSON RESTful interface for exchanging data.

------
## <a href="https://stackoverflow.com/questions/5469835/what-is-json-rest-interface">What is JSON REST interface - stackoverflow</a>

<p><a href="http://www.json.org/" rel="noreferrer">JSON</a> is a light-weight data serialization format based on a subset of JavaScript.</p>

<p>A RESTful interface is one that conforms to the constraints and characteristics of the <a href="http://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm" rel="noreferrer">REST architectural style</a>.</p>

<p>So, combining the two, a JSON RESTful interface is one that follows the REST architectural style and uses JSON as its data representation format (typically the content type <code>application/json</code>).</p>

<p>To implement a service of this kind in Java there are frameworks that can help you, such as <a href="http://jersey.java.net/" rel="noreferrer">Jersey</a> or <a href="http://www.jboss.org/resteasy" rel="noreferrer">RESTEasy</a>. Both offer additional components that support JSON (for both incoming and outgoing data).</p>

<p>Both Jersey and RESTEasy implement the JAX-RS spec, so it's possible to use either as a 'pure' Java EE way of doing things. If you want to use only the <em>Servlet</em> part of Java EE to do this, it's possible but you'll have to do things like parsing path/template parameters from the URI yourself. </p>

<p>You may find it difficult to use <code>servlet-mapping</code> elements to describe your resource URLs, and this might result in you implementing something that looks very much like JAX-RS (if you end up with one controller servlet that parses the URI and dispatches the request to another object). </p>

<p>I'd suggest reading a lot more on REST before you decide how to implement this. Here's some pointers:</p>

<ul>
<li>Communication between client and server should be <strong>stateless</strong>. Avoid the <code>HttpSession</code>.</li>
<li>REST is resource-centric, not operation-centric (like RPC). Think of the resources that your service exposes and give these URIs.</li>
<li>REST resources are manipulated through a common interface. For HTTP services, this interface is defined by the HTTP verbs (GET, POST, PUT, DELETE, etc). Make sure you read <a href="http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9" rel="noreferrer">section 9 of RFC 2616</a> to understand the semantics of each verb and the rules around what they should and should not do.</li>
<li>Study the <a href="http://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html#sec6.1.1" rel="noreferrer">response status codes and reason phrases in RFC 2616</a>. These are part of your common interface.</li>
<li>RESTful services return <em>representations</em> of resources. A representation has a content type, make sure you set this header so that clients can understand your response.</li>
</ul>

<p>Finally, if you go the 'pure Servlets' route, you may still find reading/creating JSON a lot easier using a parser library like <a href="http://baeldung.com/jackson" rel="noreferrer">Jackson</a>.</p>
   