# Solution

考虑从下往上分析。非常显然，如果从左到右的空白连续块有一个涂上了水，其他全部都要涂上水。因此可以把他们压成一个点。

如果同一行的两个点可以往下走到一个相同的点，由帕斯卡原理如果其中一个有水另一个肯定也有水。可以用并查集把他们压成一个点。

最终发现，同一行的两个节点不可能向下一层的同一个节点连边：我们形成了一个树形结构。我们不妨由上往下连边。

那么如果父节点涂上水，它的所有子孙都要涂上水。直接跑一边树形 DP 即可。

代码：

```cpp
//QDWHASD JTHF168 M2GA !
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1000+10,MOD=1e9+7;
int n,m,flg[MAXN][MAXN],id[MAXN][MAXN],fa[MAXN*MAXN],tot,us[MAXN*MAXN];
int anc[MAXN*MAXN];
int find(int k) {
	if(anc[k]==k) return k;
	return anc[k]=find(anc[k]);	
}
void merge(int u,int v) {
	u=find(u),v=find(v);
	anc[v]=u;
	return ;	
}
vector<int> G[MAXN*MAXN];
int solve(int u) {
	int ans=1;
	for(auto v:G[u]) ans*=solve(v)+1,ans%=MOD;
	return ans;	
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n*m) anc[i]=i;
	ffor(i,1,n) {
		string S; cin>>S;
		ffor(j,1,m) {
			if(S[j-1]=='.') flg[i][j]=0;
			else flg[i][j]=1;	
		}
	}
	roff(i,n-1,1) {
		ffor(j,1,m) if(flg[i][j]==0) {
			if(flg[i][j-1]!=0) ++tot;
			id[i][j]=tot;
			if(flg[i+1][j]==0) {
				int dw=id[i+1][j];
				if(fa[dw]==0) fa[dw]=tot;
				else merge(fa[dw],tot);
			}
		}
		ffor(j,1,m) if(id[i][j]) {
			id[i][j]=find(id[i][j]);
			us[id[i][j]]=1;
			if(id[i+1][j]) fa[id[i+1][j]]=find(fa[id[i+1][j]]);	
		}
	}
	ffor(i,1,tot) if(us[i]&&fa[i]) G[fa[i]].push_back(i);
	int ans=1;
	ffor(i,1,tot) if(us[i]&&fa[i]==0) ans*=solve(i)+1,ans%=MOD;
	cout<<ans;
	return 0;
}
```

空间别开小了。
