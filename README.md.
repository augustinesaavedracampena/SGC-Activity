Sintang Grains Cooperative (SGC)

> Project Description
The Sintang Grains Cooperative System is a web-based system designed to manage farmer deliveries, grain inventory, and buyer orders.

> Main Features
- Farmer Delivery Recording
- Real-Time Inventory Monitoring
- Manager Dashboard
- Monthly Reports
- Stock-Verified Buyer Order Confirmation

> Technologies Used
- HTML
- CSS
- JavaScript
- PHP
- MySQL

> GitHub Repository
https://github.com/augustinesaavedracampena/SGC-Activity.git



>Analytical Reflection

 Where did the AI initially misunderstand or overcomplicate SGC's business logic?

The AI's first model was more complicated than the interviews needed. It gave the Grain entity both an Available Quantity and a Unit of Measurement, even though the cooperative only talks about kilograms. It also stored the available stock in Grain while saying that stock would be calculated from deliveries and orders. That meant two numbers for the same thing, which is the exact problem the Cooperative Manager complained about: numbers that do not match reality.

It also treated the Inventory Report as a stored record, when a monthly report can simply be built from existing deliveries and orders. When I asked how to make the clerk's counter work faster, the first answer talked about relationships and did not answer the question until I pushed again. After my challenges, the clerk only enters Farmer ID, Grain, and kilograms, and stock is always calculated from the records.

How did collaborating with an AI on schema design differ from drawing static UML or ERD diagrams by hand?

Drawing an ERD by hand makes me decide everything first, and changing it later means redrawing. With the AI, the model was a conversation. I could ask "what happens if the buyer orders more than we have?" and see the rule written out in plain language straight away.

Mistakes appeared quickly, but so did fixes. The weakness was that the AI sounded confident even when its model had a contradiction, so I had to check it against the interviews myself. A hand-drawn diagram forces me to think about each line, while the AI is faster but needs a human to question it.

Building the prototype also tested the design. When the system had 1,000 farmers, a plain ID field was no longer enough, so quick lookup by number or name became necessary. When stock could not be both stored and calculated, I had to choose one.

In the final prototype, a delivery raises stock immediately, an order above the available stock is rejected, and each confirmed order gives the buyer a written receipt, which answers the three stakeholder complaints.

>Conclusion

I would use both next time: the AI to explore quickly, and a diagram to check that the final model makes sense.
