In attendance: Rain Vagel, Kaarel Sõrmus, Cornelia Efros, Karl Lubja, Thomas Narbeshuber

Held over Skype

Duration: 53min 47s

Most of the meeting consisted of a discussion about the architecture of the database, specifically going over our proposition for the design of the database.

As the discussed design contained more tables than the one proposed by Thomas, Thomas was not very much fond of such architecure. In his mind it makes synchronization between the web-service and app much more complicated as well as increasing the length of  the code. For example in the 30th minute Thomas said that the understands why we plan on using a separate table for Appraisers but he has previously found out that those people change a lot and there is no need for storing those people's data in the database and a text field is sufficient. Thomas had a similar issue with the Groups table, he understood very well why that could be useful but it means that the "expense" of the synchronization would increase. One of Thomas's ideas is that the less code the better as in his opinion reading somebody else's code is difficult anyway. 

In the end an agreement was made. We have to meet with the Windows team and agree on an unilateral database so that our systems match.