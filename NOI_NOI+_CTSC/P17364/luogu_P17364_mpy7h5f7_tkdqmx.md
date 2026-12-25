题意：给定一棵根节点为 $0$ 的有根树，其中根节点会在第 $0$ 天得到消息，任意一个节点在第 $t$ 天得到消息后，若有 $k$ 个子节点，则会分别在第 $t+1,t+2,\cdots,t+k$ 天得到消息，令 $i$ 号节点在第 $d_i$ 天得到消息，给定 $C_i$ 和 $D_i$，你需要排列各节点儿子得到消息的顺序使得最小化 $\sum C_i(D_i-d_i)^2$。

令 $dp_{x,t}$ 表示 $x$ 节点在第 $t$ 天得到消息时子树内的答案，令 $p$ 为 $x$ 所有子节点的一个排列，则 $dp_{x,t}=C_x(D_x-t)^2+\min_p\{\sum_{i=1}^kdp_{p_i,t+i}\}$，等价于求最小权完美匹配，使用 KM 算法解决。

为了方便实现可以使用记忆化搜索，令 $son(x)$ 表示 $x$ 的子节点数量，则时间复杂度为 $n\sum son(x)^3$，因为每个节点的状态数至多为 $n$，跑一次匈牙利算法的复杂度为 $O(son(x)^3)$，当图为菊花时取得上界 $O(n^4)$，但当单个节点的儿子数增加时，状态数会减少，所以实际常数很小，可以通过。

::::info[点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define chkmax(x,y) (x)=max((x),(y))
const int N=205,INF=0x3f3f3f3f3f3f3f3f;
struct Kuhn_Munkres{
	int ex[N],ey[N],mch[N],vis[N],sla[N],pre[N],mp[N][N];
	void match(int n,int i){
		int y=0;mch[y]=i,fill(sla,sla+n+1,INF);
		fill(vis,vis+n+1,0),fill(pre,pre+n+1,0);
		while(1){
			int x=mch[y],del=INF,pos=0;vis[y]=1;
			for(int j=1;j<=n;j++){
				if(vis[j])  continue;
				if(sla[j]>ex[x]+ey[j]-mp[x][j]){
					sla[j]=ex[x]+ey[j]-mp[x][j];
					pre[j]=y;
				}
				if(sla[j]<del)  del=sla[j],pos=j;
			}
			for(int j=0;j<=n;j++){
				if(!vis[j])  sla[j]-=del;
				else  ex[mch[j]]-=del,ey[j]+=del;
			}
			y=pos;if(mch[y]==-1)  break;
		}
		while(y)  mch[y]=mch[pre[y]],y=pre[y];
	}
	int perf_match(int n,int res=0){
		fill(mch,mch+n+1,-1);
		fill(ex,ex+n+1,0),fill(ey,ey+n+1,0);
		for(int i=1;i<=n;i++)  match(n,i);
		for(int i=1;i<=n;i++)
			if(mch[i]!=-1)  res+=mp[mch[i]][i];
		return -res;
	}
    void add(int x,int y,int w){chkmax(mp[x][y],-w);}
    void init(int n){
        for(int i=1;i<=n;i++)  fill(mp[i],mp[i]+n+1,-INF);
    }
}KM;
vector<int> v[N];
int n,c[N],d[N],r[N],ans[N][N];
int calc(int x,int t){
	if(ans[x][t]>=0)  return ans[x][t];
	int &res=ans[x][t]=c[x]*(d[x]-t)*(d[x]-t);
	if(v[x].empty())  return res;
	vector<vector<int>> mp(v[x].size()+1);
	for(int i=1;i<=v[x].size();i++){
		mp[i].resize(v[x].size()+1,0);
		for(int j=0;j<v[x].size();j++)
			mp[i][j+1]=calc(v[x][j],t+i);
	}
	KM.init(v[x].size());
	for(int i=1;i<=v[x].size();i++)
		for(int j=1;j<=v[x].size();j++)
			KM.add(i,j,mp[i][j]);
	return res=res+KM.perf_match(v[x].size());
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>n,memset(ans,-0x3f,sizeof ans);
	for(int i=1;i<=n;i++)  cin>>c[i]>>d[i]>>r[i];
	for(int i=1;i<=n;i++)  v[r[i]].push_back(i);
	cout<<calc(0,0)<<"\n";
}
```
::::
