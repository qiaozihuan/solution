首先，看到这种异或相同的题很可以先想到 $2k \oplus 2k + 1 = 1$。于是 $n$ 为奇数的情况就搞定了。只要把 $1$ 当成第一个点，$2k$ 和 $2k + 1$ 当成剩下的点，然后把这些点连成一个环即可。

公共异或和为 $0$。

这提示了我们可以通过分组的方法来解决。

#### 关于连线

![](https://cdn.luogu.com.cn/upload/image_hosting/ym6uezc3.png)

此图展示了两组点是如何连线的。

---




无解的情况就是 $n$ 大于 $1$ 且等于 $2^k$。此时除 $n$ 以外的点不管如何异或都凑不到 $n$。

同时，前缀异或和的规律对于我们分组凑相等也有帮助。于是分类讨论。

### $n \bmod 4 = 2$ 

此时前缀异或和为 $n + 1$。可以发现 $1 \oplus n = 2 \oplus n - 1 = 3 \oplus n - 2 = n+1$。到了 $4$ 好像就没有这个规律了。那么剩下的异或和就为 $n+1 \oplus n+1 \oplus n+1 \oplus n+1 = 0$。

这样你就会发现可以把 $1$ 和 $n$、$2$ 和 $n-1$ 还有 $3$ 和 $n-2$ 分别看做一个点，连成一个环，然后剩下的组和前两个点分别连一下就行了。

公共异或和为 $0$。

### $n \bmod 4 = 0$ 

此时前缀异或和为 $n$。先把 $n$ 拆出来。考虑再凑出一个 $n$。那么可以想到二进制拆分，把 $n$ 拆成若干 $2^k$ 的异或和。然后剩下的是 $n\oplus n \oplus n = n$。接下来把每组看做一个点，照样连成环就做完了。

公共异或和为 $0$。

```
#include<bits/stdc++.h>
using namespace std;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	for(int i = 1;i <= 100;i++)
    {
    	if(i % 4 == 0)
        {
            int t = i, cnt = 0, a[10];
            bool vis[105];
            memset(vis, 0, sizeof vis);
            for(int j = 6;j >= 0;j--)
                if(t >= (1 << j))
                {
                    t -= (1 << j);
                    a[++cnt] = (1 << j);
                    vis[1 << j] = 1;
                }
            if(cnt == 1) { cout << "-1\n"; continue; }
            cout << i + cnt * (i - cnt - 1) - 1 << "\n";
            for(int j = 1;j < i;j++)
                cout << j << " " << i << "\n";
            for(int j = 1;j <= cnt;j++)
                for(int k = 1;k < i;k++)
                    if(!vis[k])
                        cout << a[j] << " " << k << "\n";
        }
        if(i % 4 == 2)
        {
            if(i == 2) { cout << "-1\n"; continue; }
            cout << 4 * i - 12 << "\n";
            cout << "1 2\n1 3\n";
            cout << "1 " << i - 2 << "\n";
            cout << "1 " << i - 1 << "\n";
            cout << "2 3\n";
            cout << "2 " << i - 2 << "\n";
            cout << "2 " << i << "\n";
            cout << "3 " << i - 1 << "\n";
            cout << "3 " << i << "\n";
            cout << i - 2 << " " << i - 1 << "\n";
            cout << i - 2 << " " << i << "\n";
            cout << i - 1 << " " << i << "\n";
            for(int j = 4;j <= i - 3;j++)
            {
                cout << "1 " << j << "\n";
                cout << "2 " << j << "\n";
                cout << i << " " << j << "\n";
                cout << i - 1 << " " << j << "\n";
            }
        }
        if(i & 1)
        {
            if(i == 1) { cout << "0\n"; continue; }
            if(i == 3) { cout << "2\n1 2\n1 3\n"; continue; }
            cout << 2 * (i - 1) << "\n";
            cout << "1 2\n1 3\n";
            cout << "1 " << i - 1 << "\n1 " << i << "\n";
            for(int j = 2;j <= i - 2;j += 2)
            {
                cout << j << " " << j + 2 << "\n";
                cout << j << " " << j + 3 << "\n";
                cout << j + 1 << " " << j + 2 << "\n";
                cout << j + 1 << " " << j + 3 << "\n";
            }
        }
    }
	return 0;
}
```

##### 其他的

有人注意到这道题的题目是 **异邻或居** 吗。
