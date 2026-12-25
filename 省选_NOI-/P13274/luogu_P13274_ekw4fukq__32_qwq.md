三元太复杂了，先简化一下式子：

$$
t_i = \begin{cases}
s_i,&i\le2,\\
s_i,&s_i=s_{i-1},\\
s_i\oplus s_{i-2},&s_i\ne s_{i-1}\\
\end{cases}
$$

在这情况下，容易发现，$i$ 是动点的条件是 $s_{i-2}=1$ 且 $s_i\ne s_{i-1}$，更进一步地，容易发现只有 $110,101$ 满足条件。

注意到 $110$ 每次会往后移动 $1$，一直移动到 $s_n=0$ 然后再移动一次。如果不存在 $110$，那么就只会有 $0101$ 这种情况，然后会得到 $??00$ 的情况（$?$ 随便），根据式子的推导，如果 $s_i=s_{i-1}$ 那么它只会在内部转化。因为前面没有 $110$ 推过来，所以 $101$ 就只会在内部转化，无论如何在一步之后每个位置都不会转化，贡献至多为 $1$。

因此 $110$ 的贡献不低于 $101$ 的贡献，那么我们可以得到解法：

- 若原串存在 $110$，找到最左边的 $110$ 的 $0$ 的位置 $p$，答案为 $n-p+1$。

- 否则，若原串存在 $101$，答案为 $1$。

- 否则，答案为 $0$。

然后每个位置把它和它前两位状压起来，然后线段树维护对应区间是否有对应状态，修改就转化成 $3$ 个区间异或。

时间复杂度 $O(n\log n)$，不过为什么这么慢啊，用了 `#define int long long` 就过不了了。

```cpp
#include<bits/stdc++.h>
#define ls p<<1
#define rs p<<1|1
#define endl '\n'
using namespace std;
const int N=4e5+5;
int T,n,c,q,a[N];
long long ans;
string s;
struct node{ int val,state,tag; }t[N<<2];
void build(int p,int l,int r){
	t[p].tag=0;
	if(l==r){
		t[p].val=a[l],t[p].state=(1<<a[l]);
		return;
	}
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
	t[p].state=t[ls].state|t[rs].state;
}
int trans(int state,int c){
	int res=0;
	for(int i=0;i<8;++i) if(state>>i&1) res|=(1<<(i^c));
	return res; 
}
void Xor(int p,int l,int r,int ql,int qr,int c){
	if(ql<=l&&r<=qr){
		t[p].tag^=c;
		t[p].state=trans(t[p].state,c);
		return;
	}
	int mid=l+r>>1;
	if(ql<=mid) Xor(ls,l,mid,ql,qr,c);
	if(mid<qr) Xor(rs,mid+1,r,ql,qr,c);
	t[p].state=trans(t[ls].state|t[rs].state,t[p].tag);
}
int ask(int p,int l,int r,int c){
	if(l==r) return l;
	c^=t[p].tag;
	int mid=l+r>>1;
	if(t[ls].state&(1<<c)) return ask(ls,l,mid,c);
	return ask(rs,mid+1,r,c);
}
int solve(){
	if(t[1].state&(1<<6)) return n-ask(1,3,n,6)+1;
	if(t[1].state&(1<<5)) return 1;
	return 0;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>c>>T;
	while(T--){
		cin>>n>>q>>s,s=' '+s;
		for(int i=1;i<=n;++i) a[i]=(s[i]^'0');
		for(int i=n;i>=3;--i) a[i]|=((a[i-1]<<1)|(a[i-2]<<2));
		build(1,3,n);
		ans=solve();
		for(int i=1,l,r;i<=q;++i){
			cin>>l>>r;
			if(l+2<=min(r+2,n)) Xor(1,3,n,l+2,min(r+2,n),4);
			if(max(3,l+1)<=min(r+1,n)) Xor(1,3,n,max(3,l+1),min(r+1,n),2);
			if(max(3,l)<=r) Xor(1,3,n,max(3,l),r,1);
			ans^=(1LL*(i+1)*solve());
		}
		cout<<ans<<endl;
	}
	return 0;
}
  ```
