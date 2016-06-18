After user enter dropdowns and click "Calculate" request on server is needed.

End point : https://herokuapp.com/api/v0/get_proba

GET request is needed.

Data should be in JSON in such way :

In case of speciality way :
> ``{ 'userId'          : str,``

`> ukr: { caption: 'Українська мова і література', isTested: true, score: num },`
`> history: { caption: 'Історія України', isTested: false, score: num},`
`> math: { caption: 'Математика', isTested: false, score: num},`
`> biology: { caption: 'Біологія', isTested: false, score: num},`
`> geography: { caption: 'Географія', isTested: false, score: num},`
`> physics: { caption: 'Фізика', isTested: false, score: num},`
`> chemistry: { caption: 'Хімія', isTested: false, score: num},`
`> eng: { caption: 'Англійська мова', isTested: false, score: num},`
`> es: { caption: 'Іспанська мова', isTested: false, score: num},`
`> de: { caption: 'Німецька мова', isTested: false, score: num},`
`> ru: { caption: 'Російська мова', isTested: false, score: num},`
`> fr: { caption: 'Французька мова', isTested: false, score: num},`

`> certificateScore: num,`

>   ``'cityName'        : str,``
>   ``'uniName'         : str,``
>   ``'facultatyName'   : str,``
>   ``'specialityName'  : str,``
>   ``'fieldName'       : str }``

In case of field way:
`{ 'userId'          : str,`
  `'cityName'        : str,`
  `'fieldName'       : str,`
  `'subj1'           : {name: str, isTested: Boolean, score: num },`
  `'subj2'           : {name: str, isTested: Boolean, score: num },`
...
  `'subj10'          : {name: str, isTested: Boolean, score: num },``
 }`

Response is : 
`{
'userId' : str, 
'specializations': [ { `
      `'cityName' : str,`
      `'universityName' : str,`
      `'facultatyName': str,`
      `'specialityName': str,`
      `'specProbability' : num (-1, 0, 1, 2)
      }, {...} ...]
}`
