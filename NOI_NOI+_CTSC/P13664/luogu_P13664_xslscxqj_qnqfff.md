### 思路

首先发现删完行去删列一定不优，所以转化为求子矩阵每一行的 $\operatorname{mex}$ 的最小值和每一列的 $\operatorname{mex}$ 的最小值，这里只考虑行，列是类似的。

考虑整体二分，设当前答案区间为 $[l,r]$ 区间中点为 $mid$，我们需要判断一个子矩阵每一行是否都包括 $[l,mid]$ 内的数，考虑从左往右扫描线，我们需要对于每一行维护 $[l,mid]$ 每个数最后一次出现位置的最小值，对顶堆即可，设堆顶为 $t_i$，对于一个子矩阵 $(x,y,X,Y)$，满足条件即 $\forall_{i\in[x,X]}t_i\ge y$，线段树维护区间 $\min$ 即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,q,ans[300010];struct seg{int l,r,mi;}t[1200010];
#define lson now<<1
#define rson now<<1|1
void build(int now,int l,int r){
	t[now]={l,r,0};if(l==r) return ;
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);
}
void modify(int now,int x,int v){
	if(t[now].l==t[now].r){t[now].mi=v;return ;}
	int mid=(t[now].l+t[now].r)>>1;if(x<=mid) modify(lson,x,v);else modify(rson,x,v);t[now].mi=min(t[lson].mi,t[rson].mi);
}
int query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].mi;
	int mid=(t[now].l+t[now].r)>>1,res=1e9;if(l<=mid) res=min(res,query(lson,l,r));if(mid<r) res=min(res,query(rson,l,r));return res;
}
struct PQ{
	int siz;priority_queue<int,vector<int>,greater<int>>q,Q;
	void push(int x){q.push(x);siz++;}
	void pop(int x){Q.push(x);siz--;}
	int size(){return siz;}
	int top(){while(!q.empty()&&!Q.empty()&&q.top()==Q.top()) q.pop(),Q.pop();return q.top();} 
};
signed main(){
	n=read();m=read();q=read();vector<array<int,3>>A;for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) A.push_back({i,j,read()});
	vector<array<int,5>>Q;for(int i=1;i<=q;i++){int x=read(),y=read(),X=read(),Y=read();Q.push_back({x,y,X,Y,i});}
	function<void(int,int,int,int,int,int)>solveM=[&](int l,int r,int lA,int rA,int lQ,int rQ){
		if(lQ>rQ) return ;if(l==r||lA>rA){for(int i=lQ;i<=rQ;i++) ans[Q[i][4]]=l;return ;}int mid=(l+r)>>1;
		sort(A.begin()+lA,A.begin()+rA+1,[&](auto x,auto y){return x[1]<y[1];});sort(Q.begin()+lQ,Q.begin()+rQ+1,[&](auto x,auto y){return x[3]<y[3];});
		vector<unordered_map<int,int>>f(n+1);vector<PQ>g(n+1);vector<array<int,3>>F,G;vector<array<int,5>>L,R;
		build(1,1,n);for(int i=1,pA=lA,pQ=lQ;i<=m;i++){
			for(;pA<=rA&&A[pA][1]==i;pA++){
				if(A[pA][2]>mid){G.push_back(A[pA]);continue;}F.push_back(A[pA]);
				int x=A[pA][0],v=A[pA][2];if(f[x].count(v)) g[x].pop(f[x][v]);f[x][v]=i;g[x].push(i);modify(1,x,(g[x].size()==mid-l+1?g[x].top():0));
			}for(;pQ<=rQ&&Q[pQ][3]==i;pQ++){if(query(1,Q[pQ][0],Q[pQ][2])>=Q[pQ][1]) R.push_back(Q[pQ]);else L.push_back(Q[pQ]);}
		}for(int i=lA,j=0;j<F.size();i++,j++) A[i]=F[j];for(int i=lA+F.size(),j=0;j<G.size();i++,j++) A[i]=G[j];
		for(int i=lQ,j=0;j<L.size();i++,j++) Q[i]=L[j];for(int i=lQ+L.size(),j=0;j<R.size();i++,j++) Q[i]=R[j];solveM(l,mid,lA,lA+F.size()-1,lQ,lQ+L.size()-1);solveM(mid+1,r,lA+F.size(),rA,lQ+L.size(),rQ); 
	};solveM(0,m,0,n*m-1,0,q-1);
	function<void(int,int,int,int,int,int)>solveN=[&](int l,int r,int lA,int rA,int lQ,int rQ){
		if(lQ>rQ) return ;if(l==r){for(int i=lQ;i<=rQ;i++) ans[Q[i][4]]=max(ans[Q[i][4]],l);return ;}int mid=(l+r)>>1;
		sort(A.begin()+lA,A.begin()+rA+1,[&](auto x,auto y){return x[0]<y[0];});sort(Q.begin()+lQ,Q.begin()+rQ+1,[&](auto x,auto y){return x[2]<y[2];});
		vector<unordered_map<int,int>>f(m+1);vector<PQ>g(m+1);vector<array<int,3>>F,G;vector<array<int,5>>L,R;
		build(1,1,m);for(int i=1,pA=lA,pQ=lQ;i<=n;i++){
			for(;pA<=rA&&A[pA][0]==i;pA++){
				if(A[pA][2]>mid){G.push_back(A[pA]);continue;}F.push_back(A[pA]);
				int x=A[pA][1],v=A[pA][2];if(f[x].count(v)) g[x].pop(f[x][v]);f[x][v]=i;g[x].push(i);modify(1,x,(g[x].size()==mid-l+1?g[x].top():0));
			}for(;pQ<=rQ&&Q[pQ][2]==i;pQ++){if(query(1,Q[pQ][1],Q[pQ][3])>=Q[pQ][0]) R.push_back(Q[pQ]);else L.push_back(Q[pQ]);}
		}for(int i=lA,j=0;j<F.size();i++,j++) A[i]=F[j];for(int i=lA+F.size(),j=0;j<G.size();i++,j++) A[i]=G[j];
		for(int i=lQ,j=0;j<L.size();i++,j++) Q[i]=L[j];for(int i=lQ+L.size(),j=0;j<R.size();i++,j++) Q[i]=R[j];solveN(l,mid,lA,lA+F.size()-1,lQ,lQ+L.size()-1);solveN(mid+1,r,lA+F.size(),rA,lQ+L.size(),rQ); 
	};solveN(0,n,0,n*m-1,0,q-1);
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
