这非常的魔法啊。

我们要造一棵树对吧，去掉几乎一半的边对吧，余下的边信息锁定一个 $10 ^ {18}$ 级别的数对吧。

那就简单了，树有一种生成形式，每次连接 $(v + 1,X \mod v + 1)$，这样就可以用 Excrt 搞定了。

Excrt 已经没出现不知有多久了，不过忘了也不用担心，因为这道题的模数不超过 $4999$ 意味着可以直接枚举解决问题。

```cpp
#include <bits/stdc++.h>
#include "Alice.h"

// you may define some global variables, but it does not work if you try to transfer any information from function Alice() to function Bob() through these variables.
// you had better not use the same global variables in function Alice() and in function Bob().
long long setN(int n);
std::vector<std::pair<int,int>> Alice(){
	// add your code here
	
	// change below into your code
    long long x = setN(5000);
    std :: vector<std :: pair<int,int> >ret;
    ret.emplace_back(std :: make_pair(1,2));
    for(long long i = 2; i <= 4999; i ++){
    	ret.emplace_back(std :: make_pair(x % i + 1,i + 1));
	}
	return ret;
}
```

```cpp
#include <bits/stdc++.h>
#include "Bob.h"

const __int128 I = 1;

// you may define some global variables, but it does not work if you try to transfer any information from function Alice() to function Bob() through these variables.
// you had better not use the same global variables in function Alice() and in function Bob().
long long exgcd(long long a,long long b,long long &x,long long &y){
	if(b == 0){
		x = 1,y = 0;
		return a;
	}
	long long d = exgcd(b,a % b,y,x);
	y -= a / b * x;
	return d;
}
long long Bob(std::vector<std::pair<int,int>> V){
	// add your code here
	long long na = 1,nb = 0;
	for(unsigned i = 0; i < V.size(); i ++){
		long long at,bt;
		long long ft = (V[i].second - 1) / exgcd(na,V[i].second - 1,at,bt);
		for(int j = 0; j < ft; j ++){
			if((nb + I * j * na) % (V[i].second - 1) == V[i].first - 1){
				nb = (long long)((nb + I * j * na) % (I * ft * na));
				if(na > (1000000000000000000ll) / ft)
					return nb;
				else
					na *= ft;
				break;
			}
		}
		//printf("%lld %lld\n",na,nb);
	}
    return nb; // change this into your code
}
```
