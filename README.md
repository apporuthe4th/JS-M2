babababababab
JS 2.2 Array iets
<img width="1231" height="401" alt="image" src="https://github.com/user-attachments/assets/8959e77b-7f91-473b-afd2-fc8dcd77c5d0" />
``` JS
let stuff = ['c',5645,9393.77,"hello",true,false,"goodmorning",88,-90,777.777,90,665.33,"F"];
const int = [];
const string = [];
const bool = [];


function varCheck(value){
    if(typeof value === 'number')[
            int.push(value),
            console.log(value + " was INT"),
    ]
    else
            if(typeof value === 'string')[
            string.push(value),
            console.log(value + " was string"),
    ]
    else
            if(typeof value === 'boolean')[
            bool.push(value),
            console.log(value + " was boolean"),
    ]

};
stuff.forEach(varCheck);



console.log(int);
console.log(string);
console.log(bool);
```
