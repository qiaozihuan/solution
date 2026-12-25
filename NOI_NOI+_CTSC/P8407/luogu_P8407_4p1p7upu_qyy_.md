### [P8407 [COCI 2021/2022 #6] Superpozicija](https://www.luogu.com.cn/problem/P8407)

为了契合代码，更改了一些变量名。

#### solution

设 $len$ 为这个括号序列的长度，一对括号的位置是 $(x,y)$。

套路地将左括号视为 $1$，右括号视为 $-1$。一个括号序列合法等价于不存在 $<0$ 的前缀和，同时所有项的和 $=0$。

首先，如果一对括号都是左括号，那么一定选 $x$ 更优；同理，都是右括号时选 $y$ 更优。下文的”括号对“不再考虑这部分情况。

此时剩下的括号对一定形如 `(...)` 或 `)...(`。考虑让这些对先按某种规则选择一个答案，之后再进行调整（反悔贪心）。

考虑钦定所有这样的对强制选择 `)`。此时，可能会有一些前缀和不满足 $\ge 0$ 的条件，而如果我们更改一对括号的选择，那么这个序列的前缀和就会分别在 $[x,len]$ 和 $[y,len]$ 这两个区间各加一。

因为每次增加的是一段后缀，因此在满足前面的条件时后面的限制会变得更松。于是，我们每次找到靠前的第一个不符合条件的位置 $p$（即前缀和 $<0$ 的第一个位置），选择可以调整的括号中，$x\le p$ 的一对，按上文给后缀加一，扔掉这一对括号（显然，一对括号只能这样操作一次）。

如果满足 $x\le p$ 的括号对不只一对，应当选择 $y$ 最小的一对。

> 证明：$<p$ 的位置都已经满足条件了，所以在 $x\le p$ 的条件下，各个 $x$ 的选择没有优劣之分。此时，操作一个使得更长的后缀增加的 $y$ 一定是不劣的（对于”所有项 $=0$ 这个限制没有区别）。

下面是实现方法。

“找到第一个 $<0$ 的位置”并不需要真的找，从前往后扫一遍序列，对于每个位置一直重复操作直到它满足条件。

维护可选括号对的集合可以用优先队列，扫到一个位置后（如果有的话）就加入 $x=i$ 的括号对。按 $y$ 排序，每次取出 $y$ 最小的，操作后弹掉即可。

后缀加用差分维护，如果加的位置 $<$ 当前位置就直接加在当前位置上。扫的时候把差分标记一路推过去即可。

要操作次数不超过 $n$，所以单组询问复杂度 $O(n\log n)$。

#### code

较为好写。码风可能有点混乱……？

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
#define mkp make_pair 
const int maxn=200004,maxd=(maxn<<2);
int T_;
int n,len;char ch;
bool jiwww;
inline void NO(){if(jiwww) cout<<-1,jiwww=0;}
int a[maxn];bool isx[maxn];
int x[maxn],y[maxn],bel[maxn];
int b[maxn];
inline void add(int pos,int i){b[(pos<i)?i:pos]++;}
priority_queue <pii,vector<pii>,greater<pii> > liz;
bool ans[maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T_;
	while(T_--){
		cin>>n,len=n<<1;jiwww=1;
		for(int i=1;i<=len;i++){b[i]=0;cin>>ch;a[i]=(ch=='('?1:-1);}
		if(n&1){cout<<-1<<'\n';continue;}
		for(int i=1;i<=n;i++){
			cin>>x[i]>>y[i];bel[x[i]]=bel[y[i]]=i;isx[x[i]]=1,isx[y[i]]=0;
			if(a[x[i]]==a[y[i]]){if(~a[x[i]]) ans[i]=0,b[x[i]]++;else ans[i]=1,b[y[i]]--;}
			else{if(~a[x[i]]){ans[i]=1,b[y[i]]--;}else{ans[i]=0,b[x[i]]--;}}
		}
		while(!liz.empty()) liz.pop();
		for(int i=1;i<=len&&jiwww;i++){
			if(isx[i]&&(a[i]^a[y[bel[i]]])){liz.emplace(mkp(y[bel[i]],bel[i]));}
			b[i]+=b[i-1];
			while(b[i]<0){
				if(liz.empty()){NO();break;}
				int id=liz.top().second;liz.pop();
				ans[id]^=1,add(x[id],i),add(y[id],i);
			}
		}
		if(b[len]) NO();
		if(jiwww){for(int i=1;i<=n;i++) cout<<ans[i]<<' ';}cout<<'\n';
	}
	return 0;
}
```
