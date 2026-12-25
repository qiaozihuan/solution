博弈论。我们考虑 SG 函数。

[基本的 SG 博弈看这里。](https://zhuanlan.zhihu.com/p/569087153)

首先明确所有的瓶子里的豆子数量都可以模 $2$ 来考虑。因为每次都是在三个不同的瓶子里取出或者放入豆子。

这就相当于每次在移动和增加豆子。

所以我们把豆子作为子游戏来考虑，而不是瓶子。因为一动就要动三个瓶子。

那么得到：

$$SG(0)=0$$

$$SG(i)=\text{mex}\{SG(j)\oplus SG(k)\}$$

其中 $0\leq j \leq i-1$ 且 $0\leq k \leq j$。就是 $j$ 和 $k$ 为 $i$ 的前驱。指 $j$ 和 $k$ 放入，$i$ 拿出。$SG(i)$ 代表当一颗豆子在瓶子 $i$ 时的 SG 值。

可以 $O(n^3)$ 预处理出来 SG 表。

查询时 $i,j,k$ 按照先后顺序枚举并且记录下最小值就可以了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,t,ans,sum,ansi,ansj,ansk,sg[25];
bool vis[205];
signed main(){
	for(int i=1;i<=21;i++){
		memset(vis,0,sizeof(vis));
		for(int j=i-1;j>=0;j--){
			for(int k=j;k>=0;k--){
				vis[sg[j]^sg[k]]=1;
			}
		}
		while(vis[sg[i]]) sg[i]++;
	}
	cin>>t;
	while(t--){
		cin>>n;
		ans=sum=ansi=ansj=ansk=0;
		for(int i=1;i<=n;i++){
			int x;
			cin>>x;
			if(x&1) ans^=sg[n-i];
		} 
		if(ans){
			for(int i=0;i<n;i++){
				for(int j=0;j<i;j++){
					for(int k=0;k<=j;k++){
						if(!(ans^sg[i]^sg[j]^sg[k])){
							sum++;
							ansi=n-i-1,ansj=n-j-1,ansk=n-k-1;
						}
					}
				}
			}
			cout<<ansi<<' '<<ansj<<' '<<ansk<<'\n'<<sum<<'\n';
		}
		else cout<<"-1 -1 -1\n0\n";
	}
}
```
