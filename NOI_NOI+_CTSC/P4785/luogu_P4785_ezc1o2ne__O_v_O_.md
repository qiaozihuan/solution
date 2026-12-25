一个不依赖于 `unordered_map` 或其他哈希的且不同于题解区其他单 $\log$ 解的单 $\log$。以下用 $a$ 代指题目中的 $x$。

建出 $i$ 连向 $\lfloor\frac i2\rfloor$ 的二叉树后，考虑从根往下贪心，我们注意到 $a_i=\min(a_i,a_{2i},a_{2i+1})$ 或 $a_{2i}=\min(a_i,a_{2i},a_{2i+1})$ 时，最终只有一种交换方式。而 $a_{2i+1}=\min(a_i,a_{2i},a_{2i+1})$ 时，最终却会有两种方案，即 $a'_i=a_{2i+1},a'_{2i}=a_{2i},a'_{2i+1}=a_{i}$ 或者 $a'_i=a_{2i+1},a'_{2i}=a_{i},a'_{2i+1}=a_{2i}$，即交换 $a_i,a_{2i+1}$ 后，决定是否交换新的 $a_{2i},a_{2i+1}$。

直觉看来应该是把小的安排到左子树大的安排到右子树，但观察样例发现并非，原因是你把小的放到左子树后小的最终可能的深度更深，进而导致了小的其实在大的后面。

于是考虑设 $f_{i,j}$ 表示在 $i$ 处放一个数 $x$，想让它最终到达第 $j$ 层及以前，$x$ 最少要多大。

转移可以模拟这个数的情况，分讨这个数的大小后，根据左右子树的 $f$ 值得到他会在第几层，细节较多所以见代码。

树层数为 $O(\log n)$，所以复杂度为 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2e5+5;
int n,a[N],f[N][21];

void solve(int x,int dep){
	if(2*x>n){
		f[x][dep]=n;
		for(int j=1;j<=19;j++) f[x][j]=max(f[x][j-1],f[x][j]);
		return;
	}
	if(2*x+1>n){
		//y<a[2*x]
		solve(2*x,dep+1);
		f[x][dep]=a[2*x];
		f[x][dep+1]=n;
		for(int j=1;j<=19;j++) f[x][j]=max(f[x][j-1],f[x][j]);
		return;
	}
	solve(2*x,dep+1),solve(2*x+1,dep+1);
	f[x][dep]=min(a[2*x],a[2*x+1]);
	if(a[2*x]==min(a[2*x],a[2*x+1])){
		for(int j=dep+1;j<20;j++) f[x][j]=max(f[x][j],f[2*x][j]);
		for(int j=1;j<=19;j++) f[x][j]=max(f[x][j-1],f[x][j]);
		return;
	}
	for(int j=1;j<20;j++){
		if(f[2*x][j]>=a[2*x]){
			for(int k=1;k<20;k++) f[x][k]=max(f[x][k],f[2*x+1][k]);
			break;
		}
		if(f[2*x+1][j]>=a[2*x]){
			for(int k=1;k<20;k++) f[x][k]=max(f[x][k],f[2*x][k]);
			break;
		}
	}
	for(int j=1;j<20;j++){
		//f[2*x][j]>=a[x]
		//a[x]被换到2*x
        f[x][j]=max(f[x][j],min(f[2*x][j],a[2*x]));
		if(f[2*x][j]>=a[2*x]) break;
        f[x][j]=max(f[x][j],min(f[2*x+1][j],a[2*x]));
		if(f[2*x+1][j]>=a[2*x]) break;
	}
	for(int j=1;j<=19;j++) f[x][j]=max(f[x][j-1],f[x][j]);
}
void calc(int x){
	if(2*x>n) return;
	if(2*x+1>n){
		if(a[x]>a[2*x]) swap(a[x],a[2*x]);
		return;
	}
	if(a[x]==min({a[x],a[2*x],a[2*x+1]})){
		calc(2*x),calc(2*x+1);
	}
	else if(a[2*x]==min({a[x],a[2*x],a[2*x+1]})){
		swap(a[x],a[2*x]);
		calc(2*x),calc(2*x+1);
	}
	else{
		swap(a[x],a[2*x+1]);
		for(int j=1;j<20;j++){
			if(f[2*x][j]>=min(a[2*x],a[2*x+1])){
				if(min(a[2*x],a[2*x+1])==a[2*x+1]){
					swap(a[2*x],a[2*x+1]);
				}
				break;
			}
			if(f[2*x+1][j]>=min(a[2*x],a[2*x+1])){
				if(min(a[2*x],a[2*x+1])==a[2*x]){
					swap(a[2*x],a[2*x+1]);
				}
				break;
			}
		}
		calc(2*x),calc(2*x+1);
	}
}

signed main(){
//	freopen("swap.in","r",stdin);
//	freopen("swap.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	solve(1,0);calc(1);
//	for(int j=1;j<=n;j++){
//		cout<<j<<' ';
//		for(int k=1;k<=4;k++) cout<<f[j][k]<<' ';
//		cout<<endl;
//	}
	for(int i=1;i<=n;i++) cout<<a[i]<<' ';
	return 0;
}
```
