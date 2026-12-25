## Analysis

爆标了！成功比标程少了 $5$ 步！

先说构造，总共花费 $10n-7$ 步：

$$
D\cdot (n-1)+(RDD)\cdot(n-1)+(RDUR)\cdot(n-1)+D+L\cdot(n-1)+DL+D\cdot(n-1)
$$

这个构造的思路其实很简单，前面一堆 `D` 可以移到第一列最下面，接下来 `RDD` 是用来把自己卡到一个从左下向右上的楼梯状的形状上（通过一直在左上到右下的楼梯上走，走到尽头就到另一段反过来的楼梯了）。由于每次都执行两个 `D`，一旦中间有一列空了，就可以直接渗透到下面。否则，意味着这个楼梯没有断层，因此其一定在 $n$ 列前结束。接下来的 `RDUR` 可以保证走到这个左下至右上的楼梯的结尾那一行，然后就一直待在那一行的上面，最后再用一个 `D` 走下来。然后的一堆 `L` 可以回到楼梯的结束格右边，用 `DL` 走到楼梯下面，然后一堆 `D` 直接下去。看不懂的可以看图：

![](https://cdn.luogu.com.cn/upload/image_hosting/c309ktj5.png)

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
int main()
{
	int n;
	cin>>n;
	if(n==2)
	{
		cout<<"4\nDRDD";
		return 0;
	}
	cout<<10*n-7<<'\n';
	for(int i=1;i<=n-1;i++) cout<<"D";
	for(int i=1;i<=n-1;i++) cout<<"RDD";
	for(int i=1;i<=n-1;i++) cout<<"RDUR";
	cout<<"D";
	for(int i=1;i<=n-1;i++) cout<<"L";
	cout<<"DL";
	for(int i=1;i<=n-1;i++) cout<<"D";
}
