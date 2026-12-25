哦哦哦区了这么多天，终于成功场切一道非简单题，虽然赛后一看发现所有人都过了，但并没有人和我是一个做法，题解区也没有看到，所以就来水一篇题解。

## 思路

看到最大化最小值不难想到二分和重构树，感觉重构树也太变态了，所以我们考虑二分。

思考了一下发现在线对于每个询问二分处理不是很有前途，于是我们进行整体二分。

询问转化为查询两个点是否可以按照题目定义联通，离线维护连通性的话不难想到并查集，并查集撤销的话网格图上的很多信息不好维护，于是采用不撤销整体二分。

直接暴力搞就是当要加入一个可使用的点时，遍历整个网格，依次尝试将每个点合并进来，这个是三次方单 $\log$，疑似是可以过了，但是我并没有意识到这一点。

考虑进一步优化，显然我不需要每次都检查所有点，感性上很多距离比较远的点都是可以被优化掉的。于是考虑以一种类似于 BFS 的形式来更新，当加入一个可用点时，我检查它四联通的四个点，如果它满足要求，我就走过去。

这样有很多问题，首先这么搞你的信息是不好传递的，因为有一个曼哈顿距离在约束里，其次最坏复杂度并没有改善。我们这时注意到一个关键性质。

一个点拓展到它周边的点时，可以看作是在这个点上设立一个补给站，它的 $p$ 根据母点的 $p$ 和距离状物运算推出来。然后显然如果新的 $p$ 没有被拓展点原本的 $p$ 大，就不用把它加入队列继续更新。

## 做法

直接按这个思路做就可以，一些细节应该是容易自己得到的。

均摊下来每一层网格图中每个点都最多被更新 $p$ 次，然后再套上不撤销整体二分，严重跑不满，是比较优秀的。

时间复杂度：$O((n\times m\times p +q)\log V)$

## 代码

```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define LDB long double
#define LL long long
#define ULL unsigned long long
#define comp complex<double>
//#define int long long
//#define int __int128
//const int mod=1e9+7;
//const int mod=998244353;
const LL inf=0x3f3f3f3f,INF=0x3f3f3f3f3f3f3f3f,Inf=0x66ccff66ccff;
const double pi=acos(-1);
namespace FastIO{
	inline int read(int mod=0){
		int x=0,f=1;char ch=getchar();
		if(mod==0){while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}}
		else{while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x*10%mod+ch-48)%mod;ch=getchar();}}
		return x*f;}
	void _write(int x){if(!x)return;_write(x/10),putchar('0'+x%10);}
	inline void write(int x){
		if(x==0){putchar('0');return;}
		else if(x<0)putchar('-'),x=-x;
		_write(x);}
}
namespace FlushIO{
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
	char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
	inline int read(){
		int x=0,f=1;char ch=getchar();
		while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
		return x*f;}
	#undef getchar
}//8(:D
using namespace FastIO;
//using namespace FlushIO;
using namespace std;
queue<PII>que;
int h[305][305],p[305][305],dis[305][305],d[4][2]={{1,0},{0,1},{-1,0},{0,-1}};
int id[305][305],fa[90005],ans[200005],n,m,q,tot=0;
struct Query{int vl,vr,mid,sx,sy,tx,ty,id;};
struct Pos{int x,y,val;};vector<Pos>vec;
bool cmp1(Query x,Query y){return x.mid>y.mid;}
bool cmp2(Pos x,Pos y){return x.val>y.val;}
int getfa(int x){
	if(fa[x]==x)return x;
	return fa[x]=getfa(fa[x]);
}
inline void solve(vector<Query>q){
	vector<Query>tmp;
	for(Query qry:q){
		if(qry.vl<=qry.vr){
			Query v=qry;v.mid=(v.vl+v.vr)>>1;
			tmp.push_back(v);
		}
	}swap(tmp,q);
	if(q.empty())return;
	sort(q.begin(),q.end(),cmp1);
	for(int i=1;i<=n;++i)for(int j=1;j<=m;++j)dis[i][j]=-1;
	for(int i=1;i<=tot;++i)fa[i]=i;
	for(int i=0,j=0;i<(int)q.size();++i){
		while(j<(int)vec.size()&&q[i].mid<=vec[j].val){
			if(p[vec[j].x][vec[j].y]>dis[vec[j].x][vec[j].y]){
				dis[vec[j].x][vec[j].y]=p[vec[j].x][vec[j].y];
				que.push({vec[j].x,vec[j].y});
			}
			while(!que.empty()){
				int x=que.front().first,y=que.front().second;que.pop();
				for(int i=0;i<4;++i){
					int tx=x+d[i][0],ty=y+d[i][1];
					if(tx<1||tx>n||ty<1||ty>m)continue;
					int tmpval=dis[x][y]+h[x][y]-h[tx][ty]-1;
					if(tmpval<0)continue;
					fa[getfa(id[x][y])]=getfa(id[tx][ty]);
					if(tmpval>dis[tx][ty])dis[tx][ty]=tmpval,que.push({tx,ty});
				}
			}
			++j;
		}
		if(getfa(id[q[i].sx][q[i].sy])==getfa(id[q[i].tx][q[i].ty]))ans[q[i].id]=q[i].mid,q[i].vl=q[i].mid+1;
		else q[i].vr=q[i].mid-1;
	}solve(q);
}
int main(){
	vector<Query>qry;
	n=read(0),m=read(0),q=read(0);
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			h[i][j]=read(0),id[i][j]=++tot;
			vec.push_back({i,j,h[i][j]});
		}
	}sort(vec.begin(),vec.end(),cmp2);
	for(int i=1;i<=n;++i)for(int j=1;j<=m;++j)p[i][j]=read(0);
	for(int i=1;i<=q;++i){
		int sx=read(0),sy=read(0),tx=read(0),ty=read(0);
		qry.push_back({0,1000000000,0,sx,sy,tx,ty,i}),ans[i]=-1;
	}solve(qry);
	for(int i=1;i<=q;++i)printf("%d\n",ans[i]);
	return 0;
}
```
