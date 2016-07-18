> ```
>  `// delay : 1000ms
> function print(argArr, cb) {
>   
>   setTimeout(function() {
>     argArr.forEach(function(ele) {
>       console.log(ele);
>     });
>     cb && cb(argArr.length);
>   }, 1000);
> }
> `
> ```