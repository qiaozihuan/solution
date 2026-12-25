## 思路

最小邻项交换次数就是逆序对数，所谓目标排列即为偏序关系，原题也就是“求逆序对数，支持交换现有偏序关系中相邻两项”。

因为交换的是相邻两项，记作 $x,y$，所以对逆序对数有影响的只有 $(x,y)$ 变成 $(y,x)$，其他都不影响。

因此，求出初始逆序对数 $res$，每次询问若交换 $x,y$，则我们只需要将答案变为 $res-cnt_{x,y}+cnt_{y,x}$，其中 $cnt_{a,b}$ 表示有多少对 $(a,b)$ 满足 $b$ 在 $a$ 前面。

因此我们只需要实现一个功能：快速求 $cnt_{x,y}$。

不妨考虑根号分治。记每种颜色出现次数为 $S_{col}$,分类讨论：
1.  若 $S_x,S_y < B$，开 `vector` 存储下每种数字在原数组中出现的下标的列表，那么此时可以用双指针 $O(\max(S_x,S_y))$ 求出 $cnt$。
2.  否则，不妨设 $S_x \ge B$，我们通过扫描整个数组对于所有出现过的 $y$ 预处理出 $cnt_{x,y}$，$cnt_{y,x}=S_x S_y - cnt_{x,y}$。这种 $x$ 不会超过 $\frac{n}{B}$ 种。

最坏复杂度 $O(\frac{n^2}{B}+mB)$，基本不等式得 $B$ 应取 $100$ 左右，复杂度大约 $O(n \sqrt m)$

详见代码。

## Code

```
#include <bits/stdc++.h>
using namespace std;
const int maxn=1e5+5;
int col[maxn];
int n,k,q,lim;
int a[maxn];
int tot,id[maxn];
unordered_map<int,int> f[1005];
long long trr[maxn];
void add(int p,int x){
	while(p<=k) trr[p]+=x,p+=p&-p;
}
long long qry(int p){
	long long res=0;
	while(p) res+=trr[p],p^=p&-p;
	return res;
}
int lst[maxn];
int permu[maxn];
long long res;
int op;
vector<int> buc[maxn];
int work(int x,int y){
	if(!col[x]||!col[y]) return 0;
	int res=0;
	int p=-1;
	for(int pos:buc[x]){
		while(p+1<col[y] && buc[y][p+1]<pos) ++p;
		res+=p+1;
	}
	return res;
}
int main(){
	scanf("%d%d%d",&n,&k,&q);
	for(int i=1;i<=k;++i) permu[i]=i;
	for(int i=1;i<=n;++i){
		scanf("%d",a+i);
		++col[a[i]];
		buc[a[i]].emplace_back(i);
		res+=qry(k)-qry(a[i]);
		add(a[i],1);
	}
	lim=100;
	for(int i=1;i<=k;++i){
		if(col[i]>=lim){
			id[i]=++tot;
			lst[n+1]=0;
			for(int j=n;j;--j)
				lst[j]=lst[j+1]+(a[j]==i);
			for(int j=1;j<=n;++j)
				f[tot][a[j]]+=lst[j];//a[j] 对 i 的逆序对数
		}
	}
	while(q--){
		scanf("%d",&op);

		int x=permu[op],y=permu[op+1];

		if(id[x]){
			res-=f[id[x]][y];
			res+=1ll*col[x]*col[y]-f[id[x]][y];
		}else if(id[y]){
			res-=1ll*col[x]*col[y]-f[id[y]][x];
			res+=f[id[y]][x];
		}else{
			res-=work(x,y);
			res+=work(y,x);
		}
		printf("%lld\n",res);
		swap(permu[op],permu[op+1]);
	}
}
```
