### 思路

考虑当 $n$ 为奇数时：

当 $n=5$ 时，

首先我们设第 $i$ 行第一列为 $i$。（可以保证一定有一组解）

然后我们考虑将 $1$ 和 $n$ 抵消掉，也就是让 $1$ 与 $n$ 和其余的每个数都接触一遍，比如按如下构造。

```
1
2 5
3 5 4
4 1 3
5 1 2
```

此时我们发现，$4, 3, 2$ 互相都没有接触过，可以按 $n=3$ 的解去代入去做。

但是我们发现 $n=7$ 在递归求解时，第 $6$ 行存在了两个 $6$，于是我们考虑从前 $\frac{n-1}{2}$ 个赋值成 $n$，后 $\frac{n-1}{2}$ 个赋值成 $1$ 改为 $n$ 和 $1$ 交替赋值，然后这个问题就被解决了（证明过程过于冗长，也相对好证，所以我们给读者留做一个练习，此处不做证明。）

$n=5$ 的部分构造：

```
1
2 5
3 1 4
4 5 3
5 1 2
```

这个时候我们发现 $n$ 为奇数被解决了。

那么 $n$ 为偶数呢？

我们发现当 $n$ 为奇数时，对于所有的 $1 \le i \le n$，$a_{i, i}$ 均不同（易知），所以我们考虑在 $n$ 为偶数时先把所有的 $1 \le i \le n$ 的 $a_{i, i}$ 赋值为 $1$，接下来就可以按照奇数的方法去赋值了。

$n=6$ 的完整构造：

```
1
2 1
3 6 1
4 2 5 1
5 6 4 3 1
6 2 3 5 4 1
```

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4024;
int a[N][N],n,t,mp[2][N],tmp;
void dfs(int dep,int len){
	int cur,cse[2];
	cur=0;
	cse[0]=a[dep][len];
	cse[1]=a[n][len];
	for(int i=dep+1;i<=n;i++){
		cur^=1;
		a[i][len+1]=cse[cur];
	}
	for(int i=dep+2;i<=n;i++){
		a[i][len+2]=a[n+dep+1-i][len];
	}
	if(dep+2==n) return;
	dfs(dep+2,len+2);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	freopen("woof.in","r",stdin);
	freopen("woof.out","w",stdout);
	cin>>n>>t;
	if(n==1){
		cout<<1;
	}
	else if(n<=6){
		if(n==2){
			cout<<"1\n2 1";
		}
		if(n==3){
			cout<<"1\n2 3\n3 1 2";
		}
		if(n==4){
			cout<<"1\n2 4\n3 1 4\n4 3 2 1";
		}
		if(n==5){
			cout<<"1\n2 5\n3 5 4\n4 1 3 2\n5 1 2 4 3";
		}
		if(n==6){
			cout<<"1\n2 4\n3 6 2\n4 1 5 2\n5 3 1 6 4\n6 5 4 3 2 1";
		}
	}	
	else{
		for(int i=1;i<=n;i++){
			a[i][1]=i;
		}
		if(!(n&1)){
			for(int i=1;i<=n;i++){
				a[i][i]=1;
			}
			dfs(2,1);
		}
		else{
			dfs(1,1);
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=i;j++){
				cout<<a[i][j]<<" ";
			}
			cout<<"\n";
		}
	}
}

```
