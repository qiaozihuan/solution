# P9837 汪了个汪

[题目传送门](https://www.luogu.com.cn/problem/P9837)

讨厌构造题。去年死磕喵了个喵痛失一等。

构造真的分人。

## 思路

先说 $n$ 为奇数。

![](https://cdn.luogu.com.cn/upload/image_hosting/vubgiydd.png)

下文中“对称数”指一对数 $(i,j)$，在 $(1,2),(3,4),\dots,(n-2,n-1)$ 之中。

如图所示，红线为对称轴全部填 $n$，第一列从小到大排序，然后对称得到最后一行，最后黄线蓝线上两数交替填涂对称数即可。

感性理解一下为什么正确。 $\dfrac{n(n-1)}{2}$ 个横向相邻二元组互不相同，只能每个数都与其他所有数横向相邻 $1$ 次。

红线上 $n$ 与其他所有数恰好横向相邻 $1$ 次显而易见；蓝线黄线上，考虑每一个数放进一个 $2\times 2$、含 $2$ 对对称数、不含 $n$ 的小矩阵里，两对对称数分别为 $(x,y),(z,w)$，假设 $x$ 与 $z,w$ 分别横向、纵向相邻，则对称后 $y$ 与 $z,w$ 分别横向、纵向相邻，$x$ 便与 $w$ 横向相邻。同时每一对对称数都会在最后一行横向相邻。由此得证正确性。

至于 $n$ 为偶数，在上图中能看出 $n$ 为奇数时最右上的一排包含了小于等于 $n$ 的所有数，所以该情况只需要转化为 $n-1$ 的情况，然后在最头上和每一行最后加上一个 $n$ 即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/fjhjtzc2.png)

## 代码

```cpp
#include <iostream>

using namespace std;

int x[4010][4010];

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n,id;
	cin>>n>>id;
	if(n%2==0) id=1,n--;
	else id=0;
	for(int i=1;i<=n;i++){
		if(i%2==1){
			for(int j=1;j<=i-j+1;j++){
				x[i-j+1][j]=i+(i==n?0:j%2==0);
			}
		}
		else{
			for(int j=1;i+j-1<=n;j++){
				x[i+j-1][j]=i-(j%2==0); 
			}
		}
	}
	for(int i=3;i<=n;i++){
		if(i%2==1){
			for(int j=1;i+j-1<=n-j+1;j++){
				x[n-j+1][i+j-1]=n-i+2-(j%2==0);
			}
		}
	}
	if(id) cout<<n+1<<" \n";
	for(int i=1;i<=n;i++){
		for(int j=1;j<=i;j++) cout<<x[i][j]<<" ";
		if(id) cout<<n+1<<" \n";
		else cout<<"\n";
	}
	return 0;
}
```
