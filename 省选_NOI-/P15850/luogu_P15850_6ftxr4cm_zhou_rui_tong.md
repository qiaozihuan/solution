## 思路
考虑建立字典树模拟栈，根节点为零，从某一点一直到根节点儿子表示某一位或几位 $i$ 对应的栈的状态。

对于当前节点 $x$，每次加颜色 $c$，由于 $x$ 的颜色和 $c$ 的颜色可能相同，也可能不同，$x$ 的儿子中可能有 $c$ 也可能没有。所以既有可能回到 $father_x$，也可能去 $son_{x,c}$，也可能新建一个节点 $son_{x,c}=m+1$。对这几种情况分别处理。

字典树建立完后，$l$ 到 $r$ 的答案即为 $l-1$ 在树上对应的点与 $r$ 在树上对应的点的最短距离。用最近公共祖先计算。因为它们共有的前缀在 $l$ 到 $r$ 的区间不会加入栈，而中间的也无法删去。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,g,c[1000005],v[1000005],u[1000005],d[1000005],l,r,x,m,f[1000005][25];
unordered_map<int,int> a[1000005];
int aa(int x,int y){
	if(d[x]<d[y])swap(x,y);
	int c=d[x]-d[y],s=d[x]+d[y];
	for(int i=0;i<=20;i++){
		if(c&(1<<i))x=f[x][i];
	}
	if(x==y)return c;
	for(int i=20;i>=0;i--){
		if(f[x][i]!=f[y][i]){
			x=f[x][i];
			y=f[y][i];
		}
	}
	return s-2*d[f[x][0]];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>g;
	for(int i=1;i<=n;i++){
		cin>>c[i];
		if(v[x]==c[i])x=f[x][0];
		else{
			if(a[x][c[i]]==0){
				m++;
				d[m]=d[x]+1;
				a[x][c[i]]=m;
				v[m]=c[i];
				f[m][0]=x;
				x=m;
			}
			else x=a[x][c[i]];
		}
		u[i]=x;
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=20;j++){
			f[i][j]=f[f[i][j-1]][j-1];
		}
	}
	for(int i=1;i<=g;i++){
		cin>>l>>r;
		cout<<aa(u[l-1],u[r])<<"\n";
	}
	return 0;
} 

```
