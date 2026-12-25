$k=1$ 时做法显然。

考虑怎么通过所有边长为 $k'=\lfloor k/2 \rfloor$ 的三角形信息求出所有边长为 $k$ 的三角形信息。（这里的**信息**指一个区域的最大值及其出现次数，即下面代码里的 `val`）。

当 $k$ 为偶数时考虑如下划分：

![](https://cdn.luogu.com.cn/upload/image_hosting/m4ld8ve9.webp)

左图将其划分为了 $2$ 个边长为 $k'$ 的三角形和 $1$ 个边长为 $k'$ 的正方形。

因此可以通过这些三角形 / 正方形信息求出边长为 $k$ 的三角形信息。

正方形信息怎么求？按照右图，可以将一个边长为 $k$ 的正方形划分为 $4$ 个边长为 $k'$ 的小正方形，依然可以求出正方形信息。

但是 $k$ 为奇数的时候会有一些问题。

![](https://cdn.luogu.com.cn/upload/image_hosting/ydab34t0.webp)

如上图，如果直接用边长为 $k'$ 的三角形 / 正方形去拼边长为 $k$ 的三角形 / 正方形的话会有问题（会缺失青色部分）。需要求出青色部分的信息。

对于三角形，缺失的部分是一条长度为 $k$ 的斜线，可以用单调队列求出斜线的信息。

同理正方形缺失的部分是两条长度为 $k$ 的直线，直线的信息依然可以用单调队列求，但是右上角深色的位置算重了，需要扣掉。

这样就可以用边长为 $k'$ 的三角形 / 正方形信息，$O(nm)$ 求出边长为 $k$ 的三角形 / 正方形信息。

因此总体时间复杂度为 $O(nm \log k)$，常数可能有点大。

更多细节见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3010;
struct val{int v,c;};
inline val operator+(val x,val y){
	if(x.v!=y.v) return x.v>y.v?x:y;
	return {x.v,x.c+y.c};
} 
inline void operator+=(val &x,val y){x=x+y;}
struct Queue{
	int q[N],idx[N],ql,qm,qr;
	Queue(){ql=qm=1,qr=0;}
	void push(int v,int t){
		while(ql<=qr&&q[qr]<v) --qr;
		qm=min(qm,qr),q[++qr]=v,idx[qr]=t;
		while(qm<qr&&q[ql]==q[qm+1]) ++qm; 
	}
	void pop(int t){
		while(ql<=qr&&idx[ql]<t) ++ql;
		qm=max(qm,ql);
		while(qm<qr&&q[ql]==q[qm+1]) ++qm;
	}
	val query(){
		if(ql>qr) return {-1,0};
		else return {q[ql],qm-ql+1}; 
	}
};
int n,m,k,a[N][N];
val f[N][N],g[N][N],tmp[N][N];
void solve(int k){
	if(k==1){
		for(int x=1;x<=n;x++) for(int y=1;y<=m;y++)
			f[x][y]=g[x][y]={a[x][y],1};
	}else{
		solve(k/2);
		for(int x=k;x<=n;x++) for(int y=1;y<=m-k+1;y++)
			tmp[x][y]=g[x][y]+f[x-k/2][y]+f[x][y+k/2];
		for(int x=k;x<=n;x++) for(int y=1;y<=m-k+1;y++) f[x][y]=tmp[x][y];
		for(int x=k;x<=n;x++) for(int y=1;y<=m-k+1;y++)
			tmp[x][y]=g[x][y]+g[x-k/2][y]+g[x][y+k/2]+g[x-k/2][y+k/2];
		for(int x=k;x<=n;x++) for(int y=1;y<=m-k+1;y++) g[x][y]=tmp[x][y];
		if(k%2==0) return;
		for(int x=1;x<=n-k+1;x++){
			Queue q;
			for(int y=1;y<=m;y++){
				q.push(a[x][y],y),q.pop(y-k+1);
				if(y>=k) g[x+k-1][y-k+1]+=q.query();
			}
		}
		for(int y=k;y<=m;y++){
			Queue q;
			for(int x=1;x<=n;x++){
				q.push(a[x][y],x),q.pop(x-k+1);
				if(x>=k) g[x][y-k+1]+=q.query(); 
			}
		}
		for(int x=k;x<=n;x++) for(int y=1;y<=m-k+1;y++)
			if(g[x][y].v==a[x-k+1][y+k-1]) --g[x][y].c;
		for(int i=1;i<=n;i++){
			Queue q;
			for(int x=i,y=1;x<=n&&y<=m;x++,y++){
				q.push(a[x][y],y),q.pop(y-k+1);
				if(y>=k) f[x][y-k+1]+=q.query();
			}
		}
		for(int i=2;i<=m;i++){
			Queue q;
			for(int x=1,y=i;x<=n&&y<=m;x++,y++){
				q.push(a[x][y],x),q.pop(x-k+1);
				if(x>=k) f[x][y-k+1]+=q.query();
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(false),cin.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>a[i][j];
	solve(k);
	for(int i=k;i<=n;i++) for(int j=1;j<=m-k+1;j++) cout<<f[i][j].v<<" \n"[j==m-k+1];
	for(int i=k;i<=n;i++) for(int j=1;j<=m-k+1;j++) cout<<f[i][j].c<<" \n"[j==m-k+1];
	return 0;
}
```
