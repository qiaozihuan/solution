![](https://cdn.luogu.com.cn/upload/image_hosting/3nrv1iz8.webp)

不会下位黄了 /ll

根本想不到这种东西，拜谢 @[Shellchen](/user/935896)。

说句闲话我的代码输出格式不对怎么也过了，你们 spj 也太弱了吧（（（（

---

首先叶子数比较少显然是更好构造的，而只有一个叶子的通用解法比较困难，所以考虑至多有两个叶子的情况。这个图大概是这个形式：

![](https://cdn.luogu.com.cn/upload/image_hosting/o2zlf06x.webp)

设红色绿色两条链的异或和为 $k=x\oplus\bigoplus\limits_{i=1}^{n}i$，则对于这两条链可以分别构造两个结点 $a\oplus b = k$。

分讨 $k$ 的大小关系：

![不言而喻，一目了然.jpg](https://cdn.luogu.com.cn/upload/image_hosting/34rf5v7i.webp)

随便找一个合法的 $b=k\oplus a,d=k\oplus c$ 且 $a,b,c,d$ 两两不同然后造出这个形式的树就做完了。注意主串至少需要一个结点，如果点数不够无解。

:::info[是不是还要证个正确性来着？]{open}
这个构造出来的话肯定是对的，所以只用看有没有漏掉合法解，即找不到两两不同的 $a,b,c,d$。

- $1< k \le n$ 且 $k$ 不是二的正整数幂时，取 $a=\text{lowbit}(k),b=k\oplus a$ 就是对的；如果 $k=1$，可以取 $a=2,b=3$；如果 $k$ 是二的正整数幂，则取 $a=1,b=k+1$。如果 $k=n=2^{\lfloor\log_2{n}\rfloor}$ 则本来就是无解的。
- $k>n$ 且有解时，令 $u=2^{\lfloor\log_2{n}\rfloor}$，则可以构造 $(a,b)=(u,k\oplus u),(c,d)=(u+1,k\oplus u \oplus 1)$。
:::
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(a,b,c) for(int a=(int)b;a<=(int)(c);a++)
using namespace std;
constexpr int N=1e5+5,MOD=998244353;
int n,x,p[N];
void solve(){
	cin>>n>>x;
	int k=x,a=0,b=0,c=0,d=0,r=0;
	For(i,1,n)
		k^=i;
	if(k){
		For(i,1,n){
			int j=i^k;
			if(i>=j||j>n) continue;
			if(!a)
				a=i,b=j; 
			else{
				c=i,d=j;
				break;
			}
		}
		if((k<=n&&(!a||n<4))||(k>n&&(!c||n<5))){
			cout<<"No\n";
			return;
		}
		if(k<=n)
			c=a,d=b,a=k,b=0;
	}
	For(i,1,n){
		if(i==a||i==b||i==c||i==d)continue;
		p[i]=r,r=i;
	}
	if(k){
		p[a]=p[c]=r;
		if(b)p[b]=a;
		p[d]=c;
	}
	cout<<"Yes\n";
	For(i,1,n)
		cout<<p[i]<<" \n"[i==n];
}
int main(){
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
:::
