模拟赛 T1。当时只想到了 40 分做法。

---

40 分的 $O(n^2)$ 做法是显然的。先对原串和反串做一个哈希，然后对于每一个长度 $L$，从左到右暴力匹配。

然后对于一个合法的覆盖，如果一个串完全被两个串覆盖，那么它就可以被删掉，如图：![](https://cdn.luogu.com.cn/upload/image_hosting/6vlxv4wu.png)

于是我们发现对于一个长度 $L$ 的模版，如果可以用它覆盖，则可以用 $O(n/L)$ 个串覆盖，如图（每 2 个串就至少往右移动 $L$ 步）：
![](https://cdn.luogu.com.cn/upload/image_hosting/mrqyo10e.png)

于是我们可以贪心匹配，每次在匹配的最右的位置往左找到第一个可以匹配的位置，这一步可以 Z 函数 + ST表 + 二分解决。

对于反串的匹配，可以直接对 $S+$`#`$+S$的反串 做 Z函数解决。复杂度 $O(n\log^2n)$

然后可以发现对于每个位置是否可以匹配的状态随 $L$ 的增大只会有 $1$ 变为 $0$，于是我们可以通过并查集维护，复杂度 $O(n\log n\alpha (n))$。并查集用位运算优化（以 64 分一块，块内位运算，块间并查集），可以做到 $O(n\log n)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define F(i,l,r) for(int i=l;i<=r;i++)
using ull=unsigned long long;
using namespace std;const int A=1e6+5;
struct dat{
	ull w[A/64+5];int fa[A/64+5];
	void init(int n){
		int m=n>>6;
		F(i,0,m)fa[i]=i,w[i]=-1;
	}
	int fin(int x){return fa[x]==x?x:fa[x]=fin(fa[x]);}
	void upd(int p){
		int x=p>>6;
		w[x]&=~(1ull<<(p&63));
		if(!w[x])fa[x]=x-1;
	}
	int chk(int p){
		int x=p&63;
		ull z=w[p>>6];z=z<<63-x>>63-x;
		if(z)return (p>>6<<6)+__lg(z);
		p=fin((p>>6)-1);
		return (p<<6)+__lg(w[p]);
	}
}_x,_y;
int n,z[A*2];string s;vector<int> vx[A],vy[A];
void Z(){
	int m=n+n+1,l=1,r=0;
	F(i,2,m){
		if(i<=r){
			if(z[i-l+1]>=r-i+1){
				l=i;
				z[i]=r-i+1;
				while(r<m&&s[z[i]+1]==s[r+1])z[i]++,r++;
			}
			else z[i]=z[i-l+1];
		}else{
			l=i,r=i-1;
			while(r<m&&s[z[i]+1]==s[r+1])z[i]++,r++;
		}
	}z[1]=n;
	F(i,1,n)vx[z[i]].push_back(i);
	F(i,1,n)vy[z[m-i+1]].push_back(i);
}
int main(){cin>>s;n=s.size();
	s=" "+s+".";for(int i=n;i;i--)s.push_back(s[i]);s=s+","; 
	Z();
	_x.init(n);_y.init(n);
	
	for(int x:vx[0])_x.upd(x);
	for(int x:vy[0])_y.upd(x);
	F(i,1,n){
		int p=i+1;
		while(p<=n){
			int x=max(_x.chk(p)+i,_y.chk(min(n,p+i-1))+1);
			if(x<=p)break;
			p=x;
		}if(p>n)printf("%lld ",i);
		for(int x:vx[i])_x.upd(x);
		for(int x:vy[i])_y.upd(x);
	}return 0;
}
```

:::
