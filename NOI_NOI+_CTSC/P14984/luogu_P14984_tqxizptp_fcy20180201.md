提供一种奇妙做法。

我们先把每个时间的序列分成两部分，$0 \sim \left \lceil \frac{t}{2} \right \rceil$ 和 $\left\lceil\frac{t}{2}\right\rceil +1 \sim t$。右边一半是简单的，重点是左边一半。

左边相当于是一个环，每次操作都循环位移一次，每两次操作加入一个数。我们不妨先不让这个环循环位移，只进行插入操作，最后通过查找 $0$ 的位置来确定循环位移的情况（[银组某题](https://www.luogu.com.cn/problem/P14977)的第一种询问，这里不再赘述）。可以发现，现在“加入一个数”的操作变成了每隔两个位置插入新的数（如图所示）。

![](https://cdn.luogu.com.cn/upload/image_hosting/6ihyytq0.png)

根据这张图，我们可以自然地把数分层。回答询问时，我们就倒过来，每一层处理后删掉。

对于每一层，可以发现由于已经把后面的层删掉了，当前这一层相邻的数都隔着两个数，也就是都在形如 $3k+b$ 的位置上。那么我们就可以快速算出其中有多少在 $[l2,r2]$ 区间内，而这些数也一定在数值上是一个区间，因此再和 $[l1,r1]$ 取交即可。

考虑删掉当前层。显然我们只需要求出新的 $[l2,r2]$。 可以看出 $r2$ 需要减去当前层位置 $\le r2$ 的数的个数，$l2$ 也同理（我为了方便，一开始就把 $l2$ 减去 $1$，按类似前缀和的方式算，这样 $l2$ 和 $r2$ 的算法就完全一样了）。然后就没有然后了。

最后有一点小细节：由于我们询问开始时才求出循环位移的影响，我们还要先把给定的 $[l2,r2]$ 转化成它在环上代表的区间。而这时候它可能被断成两半（跨过了环头和尾），所以要分两段算。

一个小技巧：我钦定了环上 $0$ 一定排在第一个，即如果新数插入在 $0$ 和环尾之间，就把它看作放在环尾后面，而不是 $0$ 前面。


### 代码
有点细节

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int q,tot;
ll stx[205],stp[205],s;
ll query(ll t,ll x){//查询 t 时刻，数字 x 的位置
	if(t<2*x)return x;
	ll ct=2*x-1,cx=x;
	while(ct+cx+1<=t)ct+=cx+1,cx=ct/2;
	return cx-(t-ct);
}
ll calc(ll l1,ll r1,ll l2,ll r2,ll t){
	l1--,l2--;//先把左端点减一，按前缀和的方式算
	ll cs=(t+1)/2,ans=0;
	int ct=0;
	while(cs>=stx[ct+1])ct++;//计算总层数
	for(int i=ct;~i;i--){//倒着做，每层算完就删掉
		ll x=r2<stp[i]?0:min(cs-stx[i],(r2-stp[i])/3)+1,y=l2<stp[i]?0:min(cs-stx[i],(l2-stp[i])/3)+1;
    //算这层里位置<=r2和<=l2的数的个数
		ans+=max(0ll,min(r1,x-1+stx[i])-max(l1,y-1+stx[i]));
		r2-=x,l2-=y;//删去当前层的影响
	}
	return ans;
}
int main(){
	s=tot=1,stx[1]=stp[1]=1,stp[2]=2;
	while(1){//计算每层的开始位置和第一个数
		stx[++tot]=s+1;
		if(stp[tot]==1)stp[tot+1]=s+1&1?2:1,s+=(s+2)/2;
		else stp[tot+1]=s+1&1?1:2,s+=(s+1)/2;
		if(s>=1e18)break;
	}
	stx[tot+1]=1e18+1;
	scanf("%d",&q);
	while(q--){
		ll l1,r1,l2,r2,t;
		scanf("%lld%lld%lld%lld%lld",&l1,&r1,&l2,&r2,&t);
		ll cs=(t+1)/2+1,res=max(0ll,min(r1,r2)-max({l1,l2,cs})+1);
    //特判所有答案都在右半边的情况
		if(l1>=cs || l2>=cs){printf("%lld\n",res);continue;}
		r1=min(r1,cs-1),r2=min(r2,cs-1);
		(l2+=cs-query(t,0))%=cs,(r2+=cs-query(t,0))%=cs;//计算 [l2,r2] 在环上代表的区间
		if(l2<=r2)res+=calc(l1,r1,l2,r2,t);
		else res+=calc(l1,r1,l2,cs-1,t)+calc(l1,r1,0,r2,t);//[l2,r2]跨过环头和尾的情况
		printf("%lld\n",res);
	}
}
```
