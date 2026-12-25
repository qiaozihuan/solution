OccDreamer 巨佬上课讲的做法 /bx。

你考虑这个算法什么时候会出错，就是你算出了一个点的距离后，如果这个点还在队列里，它是不会去更新的，考虑用这个卡。

考虑构造出一个结构，使得它会让最后一个点入队 $2$ 次，且两次之间有时间差。于是你可以在最后一个点上挂再挂一个这样的结构，这样就可以卡到指数级别的。

发现下面这个图可以达到效果，而且需要的点数很少：

![](https://cdn.luogu.com.cn/upload/image_hosting/6fd9g74d.png)

模拟一下，你发现 $2$ 一直在队列里出不来，所以后面接的部分也要让 $2$ 不出来。$\frac{inf}{2}$ 再减一点即可。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int now = 1, inf = 1e6;
int main()
{
    srand(time(0));
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cout << "52 85\n";
    for(int i = 1; i <= 17; i++)
    {
        cout << now << " " << now + 1 << " " << inf << "\n";
        cout << now << " " << now + 2 << " 1\n";
        cout << now + 1 << " " << now + 2 << " 1\n";
        cout << now + 1 << " " << now + 3 << " 1\n";
        cout << now + 2 << " " << now + 3 << " " << inf / 2 << "\n";
        now += 3, inf /= 2, inf -= rand() % 5;
    }
    return 0;
}
```
:::
