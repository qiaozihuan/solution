# Solution

一眼 2-SAT。

考虑后勤者是 $0$，同谋者是 $1$。

如果不同的人 $u$ 和 $v$ 互相认识，那么 $u$ 是 $1$ 可以推出 $v$ 是 $0$。如果他们不认识，那么 $u$ 是 $0$ 可以推出 $v$ 是 $1$。

构造出一组解是 2-SAT 的经典问题。然而“2-SAT”问题的解数可能就没有那么典了。

在这道题里面，考虑我们现在构造出了一组解，后勤者的集合是 $S_1$，同谋者的集合是 $S_2$。

显然，另外一种情况，不可能有两个原来在 $S_1$ 中的人现在都不在 $S_1$ 中。因为他们必定互相认识。另一方向同理。

所以最后，$S_1$ 和 $S_2$ 分别最多各出去一个人。于是，我们可以直接枚举，然后快速判定是否合法。复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5000+10,MAXM=1e4+10;
int n,dfn[MAXM],low[MAXM],in[MAXM],col[MAXM],tot,colid;
stack<int> st;
bitset<MAXN> flg[MAXN];
void tarjan(int u) {
	dfn[u]=low[u]=++tot,in[u]=1,st.push(u);	
	int pos=u; if(pos>n) pos-=n;
	ffor(i,1,n) if(i!=pos) {
		int v=-1;
		if(flg[pos][i]&&u>n) v=i;
		if(!flg[pos][i]&&u<=n) v=i+n;
		if(v!=-1) {
			if(!dfn[v]) tarjan(v),low[u]=min(low[u],low[v]);
			else if(in[v]) low[u]=min(low[u],dfn[v]);
		}
	}
	if(low[u]==dfn[u]) {
		++colid;
		while(st.top()!=u) col[st.top()]=colid,in[st.top()]=0,st.pop();
		col[u]=colid,in[u]=0,st.pop();
	}
	return ;
}
vector<int> S1,S2;
int deg[MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {
		int cnt; cin>>cnt;
		ffor(j,1,cnt) {
			int nxt; cin>>nxt;
			flg[i][nxt]=1;
		}
	}
	ffor(i,1,n+n) if(dfn[i]==0) tarjan(i);
	S1.push_back(0),S2.push_back(0);
	ffor(i,1,n) if(col[i]==col[i+n]) return cout<<0,0;
	ffor(i,1,n) if(col[i]<col[i+n]) S1.push_back(i); else S2.push_back(i);
	int ans=0,cnt0=S1.size()-1,cnt1=S2.size()-1;
	for(auto id0:S1) if(id0) for(auto id1:S2) if(id1) deg[id0]+=flg[id0][id1];	
	for(auto id1:S2) if(id1) for(auto id0:S1) if(id0) deg[id1]+=!flg[id0][id1];
	for(auto id0:S1) for(auto id1:S2) {
		int Cnt0=cnt0-!!id0+!!id1,Cnt1=cnt1-!!id1+!!id0;
		if(!Cnt0||!Cnt1) continue ;
		int v1=0,v2=0;
		if(id0) v1=deg[id0];
		if(id1) v2=deg[id1];
		if(id0&&id1) v1-=flg[id0][id1],v2-=!flg[id0][id1];
		if(!v1&&!v2) ans++;
	}
	cout<<ans;
	return 0;
}
```
