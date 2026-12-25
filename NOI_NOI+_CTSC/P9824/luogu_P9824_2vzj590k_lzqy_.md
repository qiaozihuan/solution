场上过了 $F$ 但是没过 $L,H$，我玩原神吗。

这个 $n \le 9$ 看上去就很暧昧，基本上发现一两个性质就能做了。

考虑当选取的区间确定之后怎么做。将它从大到小排序，依次贪心覆盖就是对的。

如果将 $L,R$ 按照 $L$ 分类，那么注意到每次覆盖的都是若干个 $L$ 所对应的一段后缀。换句话说，一个 $L$ 对应的未被覆盖的 $R$ 时刻都是一段前缀。

所以对于一个 $L$，只需要存一个指针表示前缀即可。

感觉这个性质已经很强了，摁状态数 DP 然后就过了。

注意，为了让上述发现的性质起作用，要在转移中钦定选择区间的顺序一定是从大到小，否则就会退化成纯暴力 DP。

（但即使纯暴力 DP 也跑得过 $n \le 8$ /cf）

```cpp
#include<bits/stdc++.h>
#define ll long long
#define il inline
using namespace std;
const int p=1e7+7;
const ll inf=1ll<<60;
const int maxs=1000010;
il int read(){
	int x=0;
	char c=getchar();
	for(;!(c>='0'&&c<='9');c=getchar());
	for(;c>='0'&&c<='9';c=getchar())
		x=(x<<1)+(x<<3)+c-'0';
	return x; 
}
il void chkmin(ll &x,ll y){if(y<x)x=y;}
int s[10],n,k;
struct info{
	int a[10],c; 
	int val(ll sum=0){
		for(int i=1;i<=n;i++)
			sum*=n+1,sum+=a[i];
		return sum%p;
	}
	bool operator ==(info x)const{
		for(int i=1;i<=n;i++)
			if(a[i]!=x.a[i]) return 0;
		return 1;
	}
};
struct edge{
	info v;
	int c,to;
}e[2][maxs];
int head[2][p],ecnt[2];
int Find(int t,info x,int c){
	int v=x.val();
	for(int i=head[t][v];i;i=e[t][i].to)
		if(e[t][i].v==x&&e[t][i].c==c) return i;
	e[t][++ecnt[t]].v=x,e[t][ecnt[t]].c=c;
	e[t][ecnt[t]].to=head[t][v],head[t][v]=ecnt[t];
	return ecnt[t];
}
pair<int,int>st[100];
ll f[2][maxs];
ll p1[10],p2[10];
ll lim[100],top;
ll sum[100];
ll renew(info &t,int l,int r){
	ll sum=0;
	for(int i=1;i<=l;i++)
		if(t.a[i]>=r){
			sum+=(t.a[i]-r+1)*(p1[r]-p1[l-1]);
			t.a[i]=r-1;
		}
//	printf("!!!%d\n",sum);
	return sum;
}
ll calc(info t){
	ll sum=0;
	for(int i=1;i<=n;i++)
		sum+=(p2[t.a[i]]-p2[i-1])-(t.a[i]-i+1)*p1[i-1];
	return sum;
} 
bool cmp(pair<int,int>x,pair<int,int>y){
	return p1[x.second]-p1[x.first-1]>p1[y.second]-p1[y.first-1];
}
int main(){
	n=read(),k=n*(n+1)/2;
	for(int i=1;i<=n;i++)
		s[i]=read(),p1[i]=p1[i-1]+s[i];
	for(int i=1;i<=n;i++)
		p2[i]=p2[i-1]+p1[i];
	for(int i=1;i<=k;i++)
		lim[i]=inf;
	for(int i=1;i<=n;i++)
		for(int j=i;j<=n;j++)
			st[++top]=make_pair(i,j);
	sort(st+1,st+1+top,cmp);
//	for(int i=1;i<=top;i++)
//		printf("(%d,%d)\n",st[i].first,st[i].second);
	info t,M;
	memset(f,127,sizeof(f));
	for(int i=1;i<=n;i++) t.a[i]=n;
	int i1,i2; ll sum=0;
	for(int i=1;i<=n;i++) sum+=p2[n]-p2[i-1]-(n-i+1)*p1[i-1];
	f[0][Find(0,t,0)]=sum;
	for(int i=1;i<=k;i++){
		i1=i-1&1,i2=i&1,sum=0;
//		printf("!!!%d\n",ecnt[i1]);
		for(int j=1;j<=ecnt[i1];j++){
			for(int u=e[i1][j].c+1;u<=top;u++){
					t=e[i1][j].v;
//					printf("!!!%d\n",e[i1][j].c);
					sum=renew(t,st[u].first,st[u].second); 
					chkmin(f[i2][Find(i2,t,u)],f[i1][j]-sum);
					lim[i]=min(lim[i],f[i2][Find(i2,t,u)]);
				}
		}
		for(int j=1;j<=ecnt[i1];j++)
			f[i1][j]=inf,head[i2][e[i2][j].v.val()]=0;
		printf("%lld\n",lim[i]);
	}
	return 0;
}
```
