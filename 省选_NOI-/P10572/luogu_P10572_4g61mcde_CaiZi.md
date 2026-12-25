以下记 $\text{L}$ 为上面为左括号的点，$\text{R}$ 为上面为右括号的点。

如果我们经过 $1$ 条 $\text{L}\to\text{L}$ 的边，那么我们可以在这条边两端反复横跳，得到任意偶数个左括号。如果我们经过 $1$ 条 $\text{R}\to\text{R}$ 的边，那么我们可以在这条边两端反复横跳，得到任意偶数个右括号。

首先 $x,y$ 分别要是左括号和右括号，且点 $x$ 和点 $y$ 在同 $1$ 个连通块内，否则一定无解。

因此当我们可以依次走完以下路径后，且拼接起来的路径经过偶数个点，一定可以得到 $1$ 个合法括号串：
- $1$ 条不经过 $\text{R}\to\text{R}$ 的边的路径（起点为点 $x$）（可以没有）。
- $1$ 条 $\text{L}\to\text{L}$ 的边。
- $1$ 条任意路径（可以没有）。
- $1$ 条 $\text{R}\to\text{R}$ 的边。
- $1$ 条不经过 $\text{L}\to\text{L}$ 的边的路径（终点为点 $y$）（可以没有）。

拼接起来的路径经过可以偶数个点，等价于点 $x$ 和点 $y$ 存在经过偶数个点的路径。

如果以上路径无法走完，说明无法在满足条件的情况下到达 $\text{L}\to\text{L}$ 的边或 $\text{R}\to\text{R}$ 的边。因此此时只能是 $1$ 个左括号后 $1$ 个右括号依次拼接。

因此当我们可以依次走完以下路径后，一定可以得到 $1$ 个合法括号串：
- $1$ 条 $x\to\text{R}$ 的边。
- $1$ 条 $\text{R}\to\text{L}$ 的边（可以没有）。
- $1$ 条 $\text{L}\to\text{R}$ 的边（可以没有）。
- 循环 $2,3$ 步骤（可以没有）。
- $1$ 条 $\text{R}\to\text{L}$ 的边（可以没有）。
- $1$ 条 $\text{L}\to y$ 的边。

如果此时还没有得到 $1$ 个合法括号串，那么一定无解。

使用拓展域并查集维护即可，你把一个点拆成 $i,i+n$ 两个点，连接 $(u,v+n)$ 和 $(u+n,v)$。然后查询 $(x,y+n)$ 是否连通，若连通，则 $x,y$ 两点间有经过偶数个点的路径。

时间复杂度 $O((n+m+q)\alpha)$。

代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,x[500001],y[500001],f1[1000001],f2[1000001],f3[500001];
string s;
bool a[1000001],b[1000001];
inline int find1(int i){
	return f1[i]==i?i:f1[i]=find1(f1[i]);
}
inline int find2(int i){
	return f2[i]==i?i:f2[i]=find2(f2[i]);
}
inline int find3(int i){
	return f3[i]==i?i:f3[i]=find3(f3[i]);
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>m>>q>>s;
	s=' '+s;
	for(int i=1;i<=n;i++){
		f1[i]=f2[i]=f3[i]=i;
		f1[n+i]=f2[n+i]=n+i;
	}
	for(int i=1;i<=m;i++){
		cin>>x[i]>>y[i];
		if(s[x[i]]!=s[y[i]]){
			f1[find1(x[i])]=find1(y[i]+n);
			f1[find1(x[i]+n)]=find1(y[i]);
			f3[find3(x[i])]=find3(y[i]);
		}
		f2[find2(x[i])]=find2(y[i]+n);
		f2[find2(x[i]+n)]=find2(y[i]);
	}
	for(int i=1;i<=m;i++){
		if(s[x[i]]=='('&&s[y[i]]=='('){
			a[find3(x[i])]=a[find3(y[i])]=1;
		}
		if(s[x[i]]==')'&&s[y[i]]==')'){
			b[find3(x[i])]=b[find3(y[i])]=1;
		}
	}
	while(q--){
		cin>>x[1]>>y[1];
		if(s[x[1]]==')'||s[y[1]]=='('){
			cout<<"0";
		}
		else{
			if(find2(x[1])==find2(y[1]+n)&&a[find3(x[1])]&&b[find3(y[1])]){
				cout<<"1";
			}
			else if(find1(x[1])==find1(y[1]+n)){
				cout<<"1";
			}
			else{
				cout<<"0";
			}
		}
	}
	return 0;
}
```
