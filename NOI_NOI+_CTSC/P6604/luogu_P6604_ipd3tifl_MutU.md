据说考前写题解会增加rp？

[题](https://www.luogu.com.cn/problem/P6604)

对于一个区间显然跨过区间最小值位置的子区间是容易统计的。

然后考虑左右端点都在最小值一侧的情况，不妨假设都在左边 $[l,r]$ 范围内。

容斥一下有：

- 都在 $[l,r]$ $=$ 都在 $[l,n]$ $-$ 都在 $[r+1,n]$ $-$ 左端点在 $[l,r]$ 且右端点在 $[r+1,n]$

那么前面的两个东西长得一样，后面那个东西由于一定跨过了整个询问区间的最小值，可以等价于固定左端点而右端点有范围。

考虑递推出左右端点都在 $[i,n]$ 的答案，设其为 $f_i$。可以知道 $f_i=f_{i+1}$ $+$ 左端点为 $i$ 且右端点 $[i,n]$ 的答案，那么这个东西又和上面的第三项很像了。

最后只要求出固定左端点右端点不定的答案，设为 $g_i$。容易发现右端点在 $i$ 右边第一个比 $a_i$ 小的位置左边时贡献是 $a_i$，在右边则又相当于固定左端点了，可以直接利用前面求好的 $g$。

然后做完了。希望明天会是圆满的一天。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 100100;
int n,q,op,lg2[N],p[N][21],a[N];
int query(int l,int r){
	int k=lg2[r-l+1];
	if(a[p[l][k]]<a[p[r-(1ll<<k)+1][k]]) return p[l][k];
	else return p[r-(1ll<<k)+1][k];
}
namespace gen{
	typedef unsigned long long ull;
	ull S,A,B,C,lastans=0;
	ull rand(){
		return S^=(A+B*lastans)%C;
	}
};
using namespace gen;
ull lm[N],lf[N],lg[N];
ull rm[N],rf[N],rg[N];
int ans;
stack <int> st;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin>>n>>q>>op;
	lg2[1]=0;
	for(int i=2;i<N;i++) lg2[i]=lg2[i>>1]+1;
	for(int i=1;i<=n;i++) cin>>a[i],p[i][0]=i;
	for(int i=1;i<=20;i++){
		for(int j=1;j+(1ll<<i)<=n+1;j++){
			if(a[p[j+(1ll<<i-1)][i-1]]<a[p[j][i-1]]) p[j][i]=p[j+(1ll<<i-1)][i-1];
			else p[j][i]=p[j][i-1];
		}
	}
	if(op) cin>>gen::S>>gen::A>>gen::B>>gen::C;
	for(int i=1;i<=n;i++){
		while(!st.empty() && a[st.top()]>=a[i]) st.pop();
		if(st.empty()) lm[i]=0;
		else lm[i]=st.top();
		st.push(i);
		lg[i]=(i-lm[i])*a[i]+lg[lm[i]];
		lf[i]=lf[i-1]+lg[i];
	}
	while(!st.empty()) st.pop();
	for(int i=n;i>=1;i--){
		while(!st.empty() && a[st.top()]>=a[i]) st.pop();
		if(st.empty()) rm[i]=n+1;
		else rm[i]=st.top();
		st.push(i);
		rg[i]=(rm[i]-i)*a[i]+rg[rm[i]];
		rf[i]=rf[i+1]+rg[i];
	}
	for(int i=1;i<=q;i++){
		int l,r;
		if(!op) cin>>l>>r;
		else{
			l=gen::rand()%n+1;
			r=gen::rand()%n+1;
			if(l>r) swap(l,r);
		}
		int pos=query(l,r);
		ull res=a[pos]*(pos-l+1)*(r-pos+1);
		if(pos>l) res=res+rf[l]-rf[pos]-(pos-l)*rg[pos];
		if(r>pos) res=res+lf[r]-lf[pos]-(r-pos)*lg[pos];
		gen::lastans=res;
		//cout<<lastans<<'\n';
		ans^=lastans;
	}
	cout<<ans; 
	return 0;
}
```
