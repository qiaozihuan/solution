[题目传送门](https://www.luogu.com.cn/problem/P14931)
## 思路
~~从题目点进来的。~~

感觉有点简单？
:::success[关键性质]
除了最后一段外，其他每段的末尾都会是最大值。
:::
显然这样最优且可以达到。故先把序列降序。枚举 $i$，最大值在当前位置，算出的贡献仅影响 $i+1$ 的位置，所以给 $i<n$ 的情况特判就行。
## 代码
:::info[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+5;
int t,n,q,a[N],ans[N],p[N],maxx[N];
bool cmp(int x,int y){return a[x]>a[y];}
signed main(){
    scanf("%lld",&t);
    while(t--){
        scanf("%lld%lld",&n,&q);
        for(int i=1;i<=n;i++) scanf("%lld",a+i),ans[i]=0,p[i]=i;
        maxx[n+1]=0;
        for(int i=n;i>=1;i--) maxx[i]=max(maxx[i+1],a[i]);
        sort(p+1,p+n+1,cmp);
    	int mx=0,id=0,sum=0,x;
        for(int i=1;i<=n;i++){
    		sum+=a[p[i]]*a[p[i]];
    		if(p[i]>mx) mx=p[i],id=a[p[i]];
    		ans[i]=max(ans[i],sum-id*id+id*a[n]);
            if(i<n) ans[i+1]=max(ans[i+1],sum+maxx[mx+1]*a[n]);
    	}
        while(q--) scanf("%lld",&x),printf("%lld ",ans[x]);
        printf("\n");
    }
	return 0;
}

```
:::
撒花！
