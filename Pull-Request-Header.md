# Mandatory Header for Pull Request Description  
The integration team would like all Pull Requests descriptions to begin with a brief assessment of the relevance/importance/priority of the changes that are being proposed. This will help developers quickly understand whether they should prioritize incorporating your changes for their work immediately, or wait until the timing is more optimal for them to update their code. This does not take the place of the actual Pull Request explanation and documentation, but it will help other team members triage your development for their own applications. The categories are the following:  

  **Importance:**  
  **Why would you need it?:**   
  **Impacts on Results? (model species, seasons, specific regions, etc):**  

There are three valid answers to **Importance**. They are low, mid and high. Choose mid if at least some colleagues may need to stop their model runs or redo their analysis and take your change into account asap. Choose high/low if everyone/no one does. 

The second and third prompts should answer two questions for people: 
(1) How will their results/workflow be improved? 
(2) Do they need to rerun the model before they publish?

Here is an example of what this information might look like from Havala's recent monoterpene SOA yield updates:  
**Importance:** Low (no bugs). This is a science update  
**Why would you need it?:** For better PM2.5 predictions  
**Impacts on Results? (model species, seasons, specific regions, etc):** Increased biogenic SOA from monoterpenes, which are the largest source of SOA in the southeast in summer. These updates are in a new aero module: aero7  