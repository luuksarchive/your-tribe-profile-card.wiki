Welkom op de wiki van mijn visitekaartje project

Ik maak veel gebruik van flexboxes. De flexbox maakt het voor mij makkelijk om elementen altijd in het midden en of andere plekken neer te zetten.
Ik maak standaard classes voor een container, header, content en footer. Met behulp van deze classes zorg ik dat ik altijd de juist height tot mijn beschikking heb in css.

`/* Standaard flex container */`
`.container {`
`display: flex;`
`
/* Standaard flex container */
.container {
	display: flex;
	flex-flow: column;
	gap: var(--spacing);
	height: 100%;
}
.container .header,
.container .footer {
	flex: 0 1 auto;
}
.container .content {
	flex: 1 1 auto;
}
`


![unnamed](https://user-images.githubusercontent.com/47314813/189300504-d974913b-e219-4a16-a9ea-5319055b5a29.jpg)
