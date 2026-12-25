序：![](https://cdn.luogu.com.cn/upload/image_hosting/oi799pvm.png)

手模一下，发现一次操作等价于将长宽为 $(n,m)$ 的矩形变为以下四种形式：$(n+2 \times m,m)$，$(n,m+2 \times n)$，$(n+\frac{m}{2},m)$，$(n,m+\frac{n}{2})$。

正着做似乎不太好做，考虑倒着做，不妨设当前矩形两边长为 $n,m$ 且 $n \le m$。

然后将上面的矩阵变换倒过来，发现有三种情况：$(n,m)$ 可变为 $(n,m-\frac{n}{2})$，$(n,m-2 \times n)$，$(n-\frac{m}{2},m)$，这里的变换都需要仍满足两边长大于 $0$ 且均为整数才可以进行。

观察变为 $(n-\frac{m}{2},m)$ 的变换，注意到它会使得矩阵大小除以 $2$，所以它会执行不超过 $\log(n \times m)$ 次。

这启示我们只需要考虑前两种变换，注意到如果 $m \ge 4 \times n$，只能进行前两种变换，而且四次第一种变换等价于一次第二种变换，于是我们将这类过程合并，但对于最大值和最小值分别计算贡献。

然后我们发现有时候 $n,m$ 会重复，用 map 记忆化下来。这时候你惊喜的发现你通过了本题！

注意 $m = 2 \times n$ 需要特判。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
map<pair<int,int>,pair<int,int> > mp;
pair<int,int> dfs(int n,int m){
	if(n>m) swap(n,m);
	if(mp.count({n,m})) return mp[{n,m}];
	if(m>4*n){
		int val=(m-1)/(2*n);
		if(m-val*2*n<=2*n) val--;
		pair<int,int> p=dfs(n,m-2*n*val);
		if(!(n&1)) return mp[{n,m}]=make_pair(p.first+val,p.second+4*val);
		else return mp[{n,m}]=make_pair(p.first+val,p.second+val);
	}
	else if(m>2*n){
		pair<int,int> p=dfs(n,m-2*n);
		if(!(n&1)){
			pair<int,int> P=dfs(n,m-n/2);
			p.first=min(p.first,P.first),p.second=max(p.second,P.second);
		}
		return mp[{n,m}]=make_pair(p.first+1,p.second+1);
	}
	else if(m==2*n){
		if(n%2==1) return make_pair(1,1);
		return mp[{n,m}]=make_pair(1,dfs(n,m-n/2).second+1);
	}
	else{
		pair<int,int> p={(int)1e18,(int)-1e18},P={(int)1e18,(int)-1e18};
		if(!(n&1)) p=dfs(n,m-n/2);
		if(!(m&1)) P=dfs(n-m/2,m);
		return mp[{n,m}]={min(p.first,P.first)+1,max(p.second,P.second)+1};
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	auto ans=dfs(n,m);
	cout<<ans.first<<' '<<ans.second<<'\n';
	return 0;
}
```

注：本题为 NOIP 模拟赛 T1。
