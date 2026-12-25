# 前言
作者是先将序列翻转，变为统计不降序列的方案数。
# 分析
容易发现此题难点在于如何处理立即停止的条件，若没有此条件，则容易定义状态 $f_{i,j}$ 表示以第 $i$ 个元素结尾，长度为 $j$ 的不降子序列个数，那么就有状态转移方程
$$f_{i,j}=\sum_{k=1}^{i-1}[a_k \le a_i] \times f_{k,j-1}$$
离散化后用树状数组优化时间复杂度即为 $O(n^2 \log n)$。用 $g_i$ 表示长度为 $i$ 的不降子序列的方案总数，那么 
$$g_i=\sum_{j=i}^{n} f_{j,i} \times (n-i)!$$

接下来考虑处理这个限制，我们发现会算多的情况当且仅当一个上升子序列中删掉了一个元素仍然被算进了答案。我们要减去这部分的答案就是 $g_{i+1} \times (i+1) \times (n-i-1)!$，意思是长度为 $i+1$ 的不降序列删去任意一个元素，其他未包含在此不降序列的元素按照任意顺序删。总时间复杂度为 $O(n^2 \log n)$。
# 代码
```cpp
#include <bits/stdc++.h>
#define p 10007
#define N 8005
#define lowbit(x) ((x)&(-(x)))
#define ll long long
using namespace std;
int n,a[N],c[N],l,f[N][N],g[N],sum,fc[N],T;
inline int mod(int x){
	if(x<0) return x+p;
	if(x>=p) return x-p;
	return x;
}
struct ha{
	int b[N];
	inline void clear(){
		memset(b,0,sizeof(b));
	}
	inline void add(int x,int y){
		while(x<=n){
			b[x]=mod(b[x]+y);
			x+=lowbit(x);
		}
	}
	inline int query(int x){
		int sum=0;
		while(x){
			sum=mod(sum+b[x]);
			x^=lowbit(x);
		}
		return sum;
	}
};
ha b[N];//树状数组
int main(){
	scanf("%d",&T);
	fc[0]=1;
	b[0].clear();
	for(int i=1;i<N-2;i++) fc[i]=fc[i-1]*i%p;
	n=N;
	b[0].add(1,1); 
	for(int t=1;t<=T;t++){
		memset(g,0,sizeof(g));
		sum=0;
		scanf("%d",&n);
		for(int i=1;i<=n;i++){
			scanf("%d",&a[i]);
			c[i]=a[i];
			b[i].clear();
		}  
		reverse(a+1,a+1+n);//翻转 
		sort(c+1,c+1+n);
		l=unique(c+1,c+1+n)-c-1;
		for(int i=1;i<=n;i++) a[i]=lower_bound(c+1,c+1+l,a[i])-c;//离散化
		for(int i=1;i<=n;i++) for(int j=i;j;j--){
			f[i][j]=b[j-1].query(a[i]);
			b[j].add(a[i],f[i][j]); 
		}//转移f
		for(int i=1;i<=n;i++) for(int j=1;j<=i;j++) g[j]=mod(g[j]+f[i][j]*fc[n-j]%p);//统计g
		for(int i=1;i<=n;i++) sum=mod(sum+g[i]-g[i+1]*(i+1)%p);//总答案减去多余的答案
		printf("Case #%d: %d\n",t,sum); 	
	}
	return 0;
} 
```
