考虑弹飞绵羊那个题的思路。下面的所有分析认为 $n,m$ 同阶。

对每一行分块，维护从每个块出去会到达哪一行，这样空间是 $O(n\sqrt n)$ 的。

查询直接顺着块往后走即可，时间复杂度 $O(\sqrt n)$。对于询问，显然建桥只会影响到当前块的出口，暴力往前跳重构当前块即可，时间复杂度也是 $O(\sqrt n)$ 的。可以使用 `map` 维护哪些地方有桥。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int B = 320;
const int N = 1e5 + 5;
map<int, int> bridge[N];
int n, m, q, bl, country[N][B];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0); 
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n >> m >> q;
    bl = sqrt(m);
	for(int i = 1; i <= n; i++)
	{
		for(int j = 0; j <= bl; j++) country[i][j] = i;
	}
    while(q--)
    {
        int op, a;
		cin >> op >> a;
		if(op == 1)
		{
			int b;
			cin >> b;
			int st1 = a, st2 = a + 1, id = b / bl;
			for(int i = b; i >= id * bl; i--)
			{
				if(bridge[st1].count(i)) st1 = bridge[st1][i];
				if(bridge[st2].count(i)) st2 = bridge[st2][i];
			}
			swap(country[st1][id], country[st2][id]);
			bridge[a][b] = a + 1, bridge[a + 1][b] = a;
		}
		else
		{
			for(int i = 0; i <= m / bl; i++) a = country[a][i];
			cout << a << "\n";
		}
    }
    return 0;
}
```
:::
