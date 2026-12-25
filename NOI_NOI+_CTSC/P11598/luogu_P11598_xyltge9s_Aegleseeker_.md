**摘自我的 slope trick 学习笔记。**

务必阅读的：[前情提要。](https://www.luogu.com.cn/article/jl3xlxtg)

令 $f_{i,j}$ 代表考虑到前 $i$ 位，这位填 $j$ 的最小代价。则转移为：$f_{i,j}=\min\limits_{j-h\le k\le j+h}f_{i-1,k}+|a_i-j|$。

加绝对值函数用同样的方法处理。第一步可以拆成：先将 $F_{i-1}$ 的图像向左平移 $h$ 格，区间变为 $j-2h\le k'\le h$，再对 $2h$ 个 $0$ 做闵和。等价于左部向左移 $h$，右部向右移 $h$。维护两个懒标记即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
#define int long long
int n,h,k,b,ans,lfdelta,rtdelta;
int a[N];
priority_queue<int> lf,rt;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>h;
	for(int i=1;i<=n;i++) cin>>a[i],ans+=a[i];
	for(int i=1;i<=n;i++){
		if(lf.empty()){
			k=-1,b=a[i],lf.push(a[i]),rt.push(-a[i]);
			continue;
		}
		lfdelta-=h,rtdelta+=h,b+=h*k;
		k--,b+=a[i];
		if(a[i]<=lf.top()+lfdelta){
			int res=lf.top()+lfdelta;
			lf.pop();
			lf.push(a[i]-lfdelta),lf.push(a[i]-lfdelta);
			rt.push(-(res-rtdelta));
		}else if(a[i]<=-rt.top()+rtdelta){
			lf.push(a[i]-lfdelta),rt.push(-(a[i]-rtdelta));
		}else{
			int res=-rt.top()+rtdelta;
			rt.pop();
			rt.push(-(a[i]-rtdelta)),rt.push(-(a[i]-rtdelta));
			lf.push(res-lfdelta);
		}
	}
	priority_queue<int> tmp=lf;
	int mn=1e18;
	while(!tmp.empty()) mn=min(mn,tmp.top()+lfdelta),tmp.pop();
	ans=k*mn+b;
	while(!lf.empty()) ans-=(lf.top()+lfdelta-mn),lf.pop();
	cout<<ans;
	return 0;
}
```
