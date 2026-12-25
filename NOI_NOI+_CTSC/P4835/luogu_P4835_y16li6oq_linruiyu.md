~~说个题外话，这道题数据过于水了，导致直接输出 $n-2$ 就能过。~~ 希望加强以下数据吧。

看完题目，一眼看上去要满足的条件像个 3-sat，但是因为每个人不能选原来那个老师，所以其实还是 2-sat。因为我们要求的是最小能满足答案，所以我们可以直接二分这个答案，因为如果答案更大是一定能满足的，二分有单调性，所以是对的。

因为我们要跑 2-sat，所以就要来看约束条件。我们二分出的答案是最好的印象，所以不能在一个教室里上课的当然印象在答案 $mid+1$ 及其之后的人，所以直接用 2-sat 的连边方式直接连在一起，即若选了一个人在这个房间，则印象在 $mid+1$ 及其之后的人只能在另外的房间。这样就没问题了，按这样建图跑就好。

时间复杂度 $O(n^2\log n)$。代码再见！
```cpp
#include<bits/stdc++.h>
#define int long long
#define pl p<<1
#define pr p<<1|1
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
using namespace std;
// #define faster 1
constexpr int N=5000+10,mod=1000000007,inf=0x3f3f3f3f3f3f3f3f;
vector<int> G[N];
int T,n,m,to[N][N],id[N][4];
int dfn[N],low[N],tot,scc[N],cnt,stk[N],top;
bool instk[N];
inline void tarjan(int x){
	dfn[x]=low[x]=++tot;
	stk[++top]=x; instk[x]=1;
	for(int y:G[x]){
		if(!dfn[y]){
			tarjan(y);
			low[x]=min(low[x],low[y]);
		}else if(instk[y]){
			low[x]=min(low[x],dfn[y]);
		}
	}
	if(dfn[x]==low[x]){
		int y;
		cnt++;
		do{
			y=stk[top--];
			instk[y]=0;
			scc[y]=cnt;
		}while(y!=x);
	}
}
inline void build(int x){
	tot=cnt=0;
	for(int i=1;i<=n*2;i++) G[i].clear(),dfn[i]=low[i]=scc[i]=0;
	for(int i=1;i<=n;i++){
		for(int j=x+1;j<n;j++){
			int y=to[i][j];
			for(int t=1;t<=3;t++){
				if(id[i][t]&&id[y][t]){
					G[id[i][t]].push_back(id[y][1]+id[y][2]+id[y][3]-id[y][t]);
					G[id[y][t]].push_back(id[i][1]+id[i][2]+id[i][3]-id[i][t]);
				}
			}
		}
	}
}
inline bool check(int x){
	build(x);
	for(int i=1;i<=n*2;i++) if(!dfn[i]) tarjan(i);
	for(int i=1;i<=n;i++){
		if(scc[i]==scc[i+n]) return 0;
	}
	return 1;
}
signed main(){
	cin>>n;
	for(int i=1,x;i<=n;i++){
		cin>>x; x++;
		int now=i;
		for(int t=1;t<=3;t++){
			if(x==t) id[i][t]=0;
			else id[i][t]=now,now+=n;
		}
		for(int j=1;j<n;j++) cin>>to[i][j];
	}
	int l=0,r=n-1,res=n-1;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)) r=mid-1,res=mid;
		else l=mid+1;
	}
	cout<<res<<"\n";
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
