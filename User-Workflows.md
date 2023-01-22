IPFD & FVM Flow Review:

ORG1 - Stores Quest data with - IPFS Storage Provider 
Make a call to back end - QUEST Data describes what they want done JD - upload and create a content id location CID 
ORG1 - Shares CID, Desired Job & Bounty amount (FIL token acts as a bounty) 

LANCER - looks up available bounties and finds the post from ORG1
* fetches the data within the CID
Lancer applies 
Lancer gets accepted
(Offline)Does the job described

* Puts it back to the network (proof of completion) created CID
* Shares the CID of completed Quest - 
* Asks for verification
* Org reviews and confirms completion to bounty smart contract
* Org signs to release Quest Bounty to LANCER
    * CredQuest receive a percentage for platform costs 
        * Gas is paid to filecoin
        * We decide transaction fee
* Bounty is paid to LANCER
* Quest Cred is minted and sent to LANCER wallet 
    * For now our server creates standard image
        * With Metadata
            * Skill & approx hours metadata (not visible but searchable)
            * Org issuing
            * Date Received



Challenges;
*Showing pricing for Fil in USD
since its not automatic like etc in Metamask 

Next Plans:
ADD Analytic platform
- Orgs & Lancers
- showcase on their profile if they want
- LANCER-Top skills
- LANCER-Most recently used skill 
- LANCER- Roadmap, Progress 
- ORG. average speed of verifying Quests 
