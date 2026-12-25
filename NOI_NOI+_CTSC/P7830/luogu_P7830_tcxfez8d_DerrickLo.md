不妨令 $1$ 为根，不难发现我们进入一个点 $u$ 的子树再出来之后 $u$ 必然指向父亲，也就是我们只要经过一次 $u$ 那么回到 $1$ 后 $u$ 就必然指向父亲。所以经过若干次后必然所有点除了 $1$ 都指向父亲，那么之后的行动就是对于每个点 $u$，在进入 $u$ 的子树和遍历完 $u$ 的儿子 $v$ 的子树后都会经过 $u$，最后回到 $1$ 接着循环。这个顺序不难求出，记这个顺序所得到的序列为 $f$，再记每个点 $u$ 在 $f$ 中第一次出现在 $l_u$，最后一次出现在 $r_u$。

现在考虑在进入循环之前的情况，因为第一步走到的是 $c_{1,2}$，所以先将 $1$ 的儿子整体往左平移 $1$ 位。将从 $1$ 出发，且 $1$ 指向 $c_{1,1}$，回到 $1$，且 $1$ 指向 $c_{1,1}$ 的这个过程称为一次遍历。因为每次遍历至少经过一个新的点，所以最多经过 $n$ 次遍历就会达成上面的情况。观察一次遍历在干嘛，发现开始时的一段与 $f$ 相同，直到走到 $i$ 使得 $f_i$ 从未被经过，如果 $f_i$ 的第二条边指向的是父亲，那么就相当于 $i\leftarrow r_{f_i}+1$；如果 $f_i$ 的第二条边指向儿子，那么 $i\leftarrow l_{c_{f_i,2}}$。接下来的行走将会依旧按照 $f$ 的顺序，直到下一个未被经过的点为止。那么我们可以将这若干次遍历划分成 $\mathcal O(n)$ 个 $f$ 的区间，每次跳第一个未被经过的点可以使用并查集维护。那么对于询问，将询问离线下来排序，然后将询问插到对应的区间里回答即可，对于进入循环后的询问回答是容易的。时间复杂度 $\mathcal O(n+q\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q,x,k[800005],fa[800005],in[800005],out[800005],f[1600005],vis[1600005],pos[800005],cnt,ans[800005],ff[1600005];
struct nd{int x,id;friend bool operator<(const nd&a,const nd&b){return a.x<b.x;}}Q[800005];
vector<int>ve[800005],c[800005],ve2[800005];
void dfs1(int u,int f){fa[u]=f;for(int v:c[u])if(v!=f)dfs1(v,u);}
void dfs2(int u){
	cnt++,f[cnt]=u,ve2[u].emplace_back(cnt);
	for(int v:ve[u])if(v!=fa[u])dfs2(v),cnt++,f[cnt]=u,ve2[u].emplace_back(cnt);
}
int find(int x){return ff[x]==x?x:ff[x]=find(ff[x]);}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>k[i];
		for(int j=1;j<=k[i];j++)cin>>x,c[i].emplace_back(x);
	}
	dfs1(1,0),pos[1]=1;
	for(int i=0;i<k[1];i++)ve[1].emplace_back(c[1][(i+1)%k[1]]);
	for(int i=2;i<=n;i++){
		int pp=0;
		for(int j=0;j<k[i];j++)if(c[i][j]==fa[i])pp=j;
		for(int j=pp+1;j<k[i];j++)ve[i].emplace_back(c[i][j]);
		pos[i]=pp==0?0:ve[i].size()+1;
		for(int j=0;j<=pp;j++)ve[i].emplace_back(c[i][j]);
	}
	dfs2(1),ve2[1].pop_back(),cnt--;vis[1]=1;
	for(int i=1;i<=cnt+1;i++)ff[i]=i;
	for(int v:ve2[1])ff[v]=v+1;
	for(int i=1;i<=q;i++)cin>>Q[i].x,Q[i].x++,Q[i].id=i;
	sort(Q+1,Q+q+1);int j=0,sum=0;
	for(int i=1;i<=n;i++){
		int now=1;
		while(now<=cnt){
			int x=now,len=0;now=find(now);
			if(now>cnt){
				len=cnt-x+1;
				while(j<q&&Q[j+1].x<=sum+len)j++,ans[Q[j].id]=f[Q[j].x-sum+x-1];
				sum+=len;break;
			}
			len=now-x+1;
			while(j<q&&Q[j+1].x<=sum+len)j++,ans[Q[j].id]=f[Q[j].x-sum+x-1]; 
			sum+=len;
			int u=f[now];
			for(int v:ve2[u])ff[v]=v+1;
			if(pos[u]==k[u]-1)now=ve2[u].back()+1;
			else now=ve2[ve[u][pos[u]]][0];
		}
	}
	while(j<q)j++,ans[Q[j].id]=f[(Q[j].x-sum-1)%cnt+1];
	for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
}
```
