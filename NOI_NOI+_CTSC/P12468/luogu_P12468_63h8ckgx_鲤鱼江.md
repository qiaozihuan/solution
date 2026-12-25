随便写了一发不知道为啥就最优解了？

仔细看了一下发现出题人是不是没加 `inline`。

最开始这个东西是冲着 $50$ 到 $80$ 分去的，过过去之后以为是假的，看了题解才发现挺有道理。

首先钦定 $x>y$，则最后一定是 $\exist k\in\N,x=ky$。

发现经典的乘积式，考虑对 $y$ 和 $\sqrt x$ 的关系进行阈值分治。

$y\le \sqrt x$ 时枚举 $y$ 最后变成啥样，否则枚举 $k$。

发现确定了 $k$ 或者 $y$ 的最后样子之后答案好算，不再赘述。

交上去之后含泪 $30$ 分，于是加上一个剪枝：如果此时 $y$ 的变化量已经超过了 $ans$，那么再枚举就没有意义了，直接 ```break``` 后拿下最优解。

```
/*
	首先钦定 x>y。
	y*y<=x 则枚举 y 的变化量，否则 x/y 一定很小。
	好像是根号的。视常数有 50 到 80 分。
	有一个剪枝是如果 y 的变化量已经超过答案直接 break。 
	有点能跑啊，没大样例？ 
*/

#include<bits/stdc++.h>
#define int long long
#define endl '\n'

using namespace std;

int T,x,y,ans;

inline int Calcy(int z){//y 变成 z，至少几步满足条件 
	return min(x-x/z*z,((x-1)/z+1)*z-x)+(y<z?z-y:y-z);
}
inline int CalcK(int k){//k=x/y
	return min(abs(x/k*k-x)+abs(x/k-y),abs(x/k*k+k-x)+abs(x/k+1-y)); 
}

int Calc(){
	
	if(y<=x/y){//md 会炸 longlong，没素质。 
		ans=Calcy(y);
		for(int i=1;i<ans;++i)  ans=min(ans,min(Calcy(y+i),Calcy(y-i)));
		//不会 <0
	}else {
		ans=CalcK(x/y);
		for(int i=x/y;y-x/i<ans;++i) ans=min(ans,CalcK(i));
		for(int i=x/y;x/i-y<ans;--i) ans=min(ans,CalcK(i));
	}
	return ans;
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>T;
	while(T--){
		cin>>x>>y;
		if(x<y) swap(x,y);
		if(x%y) cout<<Calc()<<endl;
		else cout<<0<<endl;
	}
	return 0;
}
```
