先考虑 $1 \times n$ 的折纸怎么做。我们想一下他折叠的过程。相当于从下往上有 $1$ 到 $n$ 共 $n$ 个点，我们把一条纸片穿过这些点，使得每个点对应的数和纸片上写的数相同。

这里给两组情况，分别是 ```3 1 7 6 5 4 2``` 和 ```1 3 4 2```。它们是这么折叠的：

![](https://cdn.luogu.com.cn/upload/image_hosting/2vjoco36.png)

解释一下上图，红线横着的部分长度为 $1$ ，代表着纸片上的一个数字。而红线竖着的部分本质上没有厚度，只是使用它来判断折叠是否合法。

第一组是有解的，而第二组，由于在 $4$ 到 $2$ 时，线段出现了交叉，所以是无解的。

判断是否合法就是模拟纸折的过程，每折一次就调转方向，把所有行走途经的竖线看成一条线段，如果最终左边或右边存在两条线段**相交且不包含**，则代表出现了交叉，无解。否则一定有解。

另外可以证明，过程中的每次折叠只会使折纸长度减一。

因为我们的判定本质只考察了最终折纸的上下层连接结构。其它可行的折叠方案也一定能用长度减一的方式折叠出来。

现在拓展到 $n \times m$ 的情况。考虑最终折叠起来的结构，除了左右折叠会把两层纸片从**左右连接**，上下折叠也会把两层纸片从**前后连接**。

我们发现二者是互不影响的，于是可以分别**从所有行和所有列**去判断他们是否合法。

判断的过程和 $1 \times n$ 的情况本质相同，虽然升了一维，但我们不去考虑怎么连接每一层，而是**只判断最终的折叠序列是否合法**。把不同的行放进公用的 $n \times m$ 个点里面一起做就行。注意每行的决策必须相同（也就是初始方向相同）。上述的过程对于列的判断是同理的。

这里贴下代码：

```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int N=205;
int T,n,m,a[N][N];
vector<pair<int,int> > e[2];
void work(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			cin>>a[i][j];
	e[0].clear(),e[1].clear();
	for(int i=1;i<=n;i++){
		for(int j=1;j<m;j++){
			int L=a[i][j],R=a[i][j+1];
			if(L>R) swap(L,R);
			for(auto it:e[j&1]){
				int la=it.first,ra=it.second,lb=L,rb=R;
				if(la<lb&&ra>lb&&ra<rb) return cout<<"Cheat\n",void();
				swap(la,lb),swap(ra,rb);
				if(la<lb&&ra>lb&&ra<rb) return cout<<"Cheat\n",void();
			}
			e[j&1].pb({L,R});
		}
	}
	e[0].clear(),e[1].clear();
	for(int i=1;i<=m;i++){
		for(int j=1;j<n;j++){
			int L=a[j][i],R=a[j+1][i];
			if(L>R) swap(L,R);
			for(auto it:e[j&1]){
				int la=it.first,ra=it.second,lb=L,rb=R;
				if(la<lb&&ra>lb&&ra<rb) return cout<<"Cheat\n",void();
				swap(la,lb),swap(ra,rb);
				if(la<lb&&ra>lb&&ra<rb) return cout<<"Cheat\n",void();
			}
			e[j&1].pb({L,R});
		}
	}
	cout<<"AllRight\n";
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--) work();
	return 0;
}
```

说句闲话，成为折纸大湿的最好方法是：**A了这道题**

**祝你们成功（滑稽**
