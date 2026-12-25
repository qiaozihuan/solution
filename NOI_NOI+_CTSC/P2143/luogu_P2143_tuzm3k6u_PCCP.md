## 前置知识：

* 矩阵树定理，简要说明请看 [P4111 zhy137036 的题解](https://www.luogu.com.cn/problem/solution/P4111)，抽象但详细的证明请看 [oiwiki](https://oi-wiki.org/graph/matrix-tree/)；

* 最小生成树相关性质。

## 思考做法：

最小生成树有一个性质，就是每一个最小生成树上，同一权值的边的数量是固定不变的，且不同权值的边之间互不影响。我印象里我第一次是在一道利用这个性质来复杂离线用并查集统计方案的题目里看到这条性质的，具体是那一道已经忘记了，读者可以帮我一起回想一下这道题是什么来着。

### 这里简要证明一下这个性质：

假设当前权值为 $ w $，我们已经完成了所有权值小于等于 $ w $ 的边的构造，形成了最小生成树森林。我们删去一条边就会改变连通性；增加一条剩余边，则这一条边连接的两点都一定在同一个连通块内，这条边的存在就是多余的。所以数量具有唯一性。由于数量唯一，所以不同边权之间不会影响某一边权的数量。

那到这里，做法就很明晰了。求某一边权下最小生成树的方案数，再把不同边权乘起来即可。

求最小生成树的方案数，用矩阵树定理即可。这里我们用辗转相除法的高斯消元，其时间复杂度是 $ \Theta(n^3+n^2\log_2{P}) $ 的，这里的 $ P $ 是模数，由于这里 $ \log_2{P} < 15 $，所以我们视时间复杂度为 $ O(n^3) $。

## 实现细节：

* 无论你怎么构造矩阵，你都必须保证矩阵内的所有点都有边，即矩阵内对应的行列上的值不能都为空。

* 同一权值内可能生成最小生成树森林。

* 一条边的两端点可能此前早已在同一连通块内。

这里为了解决这些问题。我选择向每一条的两端点的父节点连边，把端点的父节点加入矩阵；接着把所有该边权的边合并；然后对于剩下的父节点，同虚拟源点连边。

这样，同时保证最小生成树森林变为了单一最小生成树（步骤三），也保证虚拟源点不会向一个原虚拟源点连多条边而增加方案数（步骤二和三），这样正确性不受影响。

## 代码：

我调了一天的代码，还是别复制了吧。

```cpp
#include<iostream>
#include<cmath>
#include<algorithm>
#include<cstdio>
#include<cstring>
#include<vector>
#include<queue>
#include<stack>
#include<set>
using namespace std;
#define int long long
const int N=110;
const int M=1e3+10;
const int mod=31011;
int n,m,fa[N],blocnt;
long long res=1;
bool st[N];
struct edge{
	int x,y,w;
}e[M];
bool cmp(edge a,edge b){
	return a.w<b.w;
}
struct matrix{
	int n;
	long long a[N][N];
}lap;
int Gauss(){
	int ans=1;
	lap.n--;
	for(int i=1;i<=lap.n;++i) {
		for(int k=i+1;k<=lap.n;++k) {
			while(lap.a[k][i]) {
				int d=lap.a[i][i]/lap.a[k][i];
				for(int j=i;j<=lap.n;++j){
					lap.a[i][j]=(lap.a[i][j]-1LL*d*lap.a[k][j]%mod+mod)%mod;
				}
				swap(lap.a[i],lap.a[k]);
				ans=-ans;
			}
		}
		ans=1LL*ans*lap.a[i][i]%mod;
		ans=(ans+mod)%mod;
	}
	return ans;
}
int find(int x){
	if(fa[x]==x){
		return x;
	}
	return fa[x]=find(fa[x]);
}
void unify(int x,int y){
	fa[find(y)]=find(x);
}
int seq[N],cnt;
main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%lld%lld%lld",&e[i].x,&e[i].y,&e[i].w);
	}
	sort(e+1,e+m+1,cmp);
	int ceiling=0;
	for(int i=1;i<=n;i++){
		fa[i]=i;
	}
	blocnt=n;
	for(int i=1;i<=m;i++){
		if(find(e[i].x)!=find(e[i].y)){
			blocnt--;
			unify(find(e[i].x),find(e[i].y));
		}
		if(blocnt==1&&!ceiling){
			ceiling=e[i].w;
		}
	}
	if(blocnt>1){
		printf("0\n");
		exit(0);
	}
	for(int i=1;i<=n;i++){
		fa[i]=i;
	}
	int cur;
	for(int i=1;i<=m;i++){
		cur=i;
		if(e[i].w>ceiling){
			break;
		}
		for(;i<=m;i++){
			int fx=find(e[i].x),fy=find(e[i].y);
			if(fx!=fy){
				if(!seq[fx]){
					seq[fx]=++cnt;
				}
				if(!seq[fy]){
					seq[fy]=++cnt;
				}
				lap.a[seq[fx]][seq[fx]]++;
				lap.a[seq[fy]][seq[fy]]++;
				lap.a[seq[fx]][seq[fy]]--;
				lap.a[seq[fy]][seq[fx]]--;
			}
			if(e[i].w!=e[i+1].w){
				break;
			}
		}
		for(int j=cur;j<=i;j++){
			int fx=find(e[j].x),fy=find(e[j].y);
			if(fx!=fy){
				unify(fx,fy);
			}
		}
		for(int j=1;j<=n;j++){
			int fj=find(j);
			if(!st[fj]&&seq[fj]){
				lap.a[seq[fj]][seq[fj]]++;
				lap.a[cnt+1][cnt+1]++;
				lap.a[seq[fj]][cnt+1]--;
				lap.a[cnt+1][seq[fj]]--;
			}
			st[fj]=true;
		}
		lap.n=cnt+1;
		res*=Gauss();
		res%=mod;
		for(int j=1;j<=n;j++){
			st[j]=false;
			seq[j]=0;
			for(int k=1;k<=n+1;k++){
				lap.a[j][k]=0;
			}
		}
		cnt=0;
	}
	printf("%lld\n",(res%mod+mod)%mod);
}
```
