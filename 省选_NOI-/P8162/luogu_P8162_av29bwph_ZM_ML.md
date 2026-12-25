**题意清晰，直接开始分析。**

## 分析

有两个很显然的**结论**：

1. 先去所有获得支持者的州演讲，再去其他的州演讲；

1. 所有人集中在一个州演讲会比一人去一个州演讲要更优。

并且对于最优解来说，在第 $i$ 个州所演讲的时间只可能是 $0$，$a_i$，$b_i$ 这三种可能。所以 _直接按 $b_i$ 从小到大排序，再对剩下的 $a_i$ 从小到大排序，动规求出最大值即可_ 。

这是一个假的贪心，因为有可能对于你所选的 $b_i$ 来说，选择它对应的 $a_i$ 可能贡献更大。所以我们要在这基础上再修改一下：

- 按 $b_i$ 从小到大排序，按照这个顺序演讲；

- 但是不一定每一个 $i$ 我们都会选择，因为可能在第 $i$ 个州演讲 $a_i$ 的时间比演讲 $b_i$ 的时间更优；

- 所以我们设出 $f_{i,j}$ 表示到第 $i$ 个州时，有 $j$ 个州获得了支持者所用的最小时间；

- 然后我们从 $0 \sim j$ 进行枚举，当前已经花费的时间和剩下演讲时间求和，并且取一个最小值。

## Code

```c
#include<cstdio>
#include<algorithm>
#define min(a,b) (a<b?a:b)
using namespace std;
const int N=505,inf=1e9;
inline int read(){
	int x=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		x=(x<<3)+(x<<1)+c-48;
		c=getchar();
	}
	return x*f;
}
int n,k,a[N];
double ans=inf,f[N][N];
struct node{
	int a,b;
}p[N];
inline bool cmp(node x,node y){
	return x.b<y.b;
}
int main(){
	n=read(),k=read();
	for(int i=1;i<=n;i++){
		p[i].a=read(),p[i].b=read();
		if(p[i].b==-1)p[i].b=inf;
	}
	sort(p+1,p+n+1,cmp);
	for(int x=0;x<=k;x++){
		for(int i=1;i<=n;i++)a[i]=p[i].a;
		for(int i=0;i<=n;i++)for(int j=0;j<=n;j++)f[i][j]=inf;
	    f[0][0]=0;
	    double res=inf;
	    for(int i=1;i<=n;i++){
	        for(int j=0;j<=min(x,i);j++){
	            f[i][j]=f[i-1][j]+1.0*p[i].a/(x+1);
	            if(j>=1&&p[i].b!=inf)f[i][j]=min(f[i][j],f[i-1][j-1]+1.0*p[i].b/j);
	        }
	    }
	    for(int i=k;i<=n;i++)res=min(res,f[i][x]);
	    for(int i=k;i>=x;i--){
	        sort(a+i+1,a+n+1);
	        double sum=0;
	        for(int j=i+1;j<=k;j++)sum+=a[j];
	        res=min(res,f[i][x]+sum/(x+1));
	    }
	    ans=min(ans,res);
	}
	printf("%.10lf",ans);
	return 0;
}
```
