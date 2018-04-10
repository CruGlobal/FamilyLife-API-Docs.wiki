## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | User session segment Id
sessionId | Integer | AOP user session Id
segmentNumber | Integer | Required field
segmentType | Integer | Required field and valid values are: `Take Aim` and `Arrow Project`
generalAnswers | Array | Array with general answers, should be set for Take Aim segment type
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; id | Integer | Answer record id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; questionCode | String | Required value, valid question code format:<br/> General take aim segment questions - `S.0.0.0`<br/> Arrow project segment questions - `A.0.0`<br/> *Refer to AOP Requirements document for actual numbering*
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; dataType | String | Valid values are: `String`, `Boolean`, `Number`, `Array` and `Object`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; answer | Dymanic | 
childSpecificAnswers | Array | Array with child specific answers, can be set for Arrow Project segment type
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; id | Integer | Answer record id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; arrowId | Integer |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; questionCode | String | Required value, valid question code format:<br/> Arrow project segment questions - `A.0.0`<br/> *Refer to AOP Requirements document for actual numbering*
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; isUsedForDigitalArrow | Boolean | Flag to specify whether the answer is used for contract child digital arrow 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; dataType | String | Valid values are: `String`, `Boolean`, `Number`, `Array` and `Object`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; answer | Dymanic |
updatedAt | DateTime | Record last update date (UTC)