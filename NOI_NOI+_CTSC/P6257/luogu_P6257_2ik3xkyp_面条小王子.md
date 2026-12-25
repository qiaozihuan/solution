如果我们真按照题目的方式得到（每个夫人的名字的）字符串（下文称**名字串**），大概率连存储名字串都够呛，更何况对字符串操作。

于是我们考虑**将名字串反转**，这样我们存储可以用 Trie 的形式，暂时不用考虑空间问题。同时我们**要将询问串反转**。

题目转化成：对于每个**询问串**，问此串是多少个给定的**名字串**的**一个后缀**。

考虑建 AC 自动机。为叙述方便，以下 $s[i]$ 代表从 AC 自动机**根结点**到**点 $i$** 所组成的字符串。

我们知道对于 AC 自动机的结点 $u$，它的一个失配指针 $fail[u]$ 的含义是：$s[fail[u]]$ 是 $s[i]$ 的**最长后缀**之一。

于是我们考虑讲**名字串**和**询问串**共同建立 AC 自动机，发现一个询问串 $S$ 是一个名字串 $T$ 的一个后缀，当且仅当此串 $T$ 在 AC 自动机上的对应点通过跳 $fail$ 指针能跳到 $S$ 在 AC 自动机上的对应点。

所以我们记 $cnt[i]$ 为 $s[i]$ 为多少串的一个后缀。

刚开始给每个名字串的对应点 $u$，让 $cnt[u] = 1$ 。

以 AC 自动机上的失配指针为边建一个有向无环图，做拓扑排序来转移贡献。

具体见代码。

```cpp
const int N = 1000010, M = 2000010;

...

struct AC_tree
{
    int tr[M][26], Fail[M], idx = 0;
	int id[M], ID[M], cnt[M];
    int q[M], hh = 0, tt = 0;
    void insert(int u, int p, int c)
    {
		p = id[p];
		if (!tr[p][c]) tr[p][c] = ++ idx;
		id[u] = tr[p][c], ++ cnt[id[u]];
    }
	void insert(char *str, int len, int u) // 在本代码中 str 在 insert 调用之前便反转过了
    {
        int now = 0;
        for (register int i = 1, t; i <= len; ++ i)
        {
            t = str[i] - 'A';
            if (!tr[now][t]) tr[now][t] = ++ idx;
            now = tr[now][t];
        }
		ID[u] = now;
    }
    void build_AC()
    {
        for (register int i = 0; i < 26; ++ i) if (tr[0][i]) q[ ++ tt] = tr[0][i];
        while (hh < tt)
        {
            int u = q[ ++ hh], v;
            for (register int i = 0; i < 26; ++ i)
            {
                v = tr[u][i];
                if (!v) tr[u][i] = tr[Fail[u]][i];
                else
                {
                    Fail[v] = tr[Fail[u]][i];
                    q[ ++ tt] = v;
                }
            }
        }
    }

	int h[M], e[M], ne[M], idx_g;
	int d[M];
	void add(int a, int b) {e[idx_g] = b, ne[idx_g] = h[a], h[a] = idx_g ++ ;}
	void build_graph()
	{
		for (register int i = 0; i <= idx; ++ i) h[i] = -1;
		for (register int i = 1; i <= idx; ++ i) add(i, Fail[i]), ++ d[Fail[i]];
	}
    void topu()
    {
		hh = tt = 0;
		for (register int i = 0; i <= idx; ++ i) if (!d[i]) q[ ++ tt] = i;
		while (hh < tt)
		{
			int t = q[ ++ hh];
			for (register int i = h[t]; i != -1; i = ne[i])
			{
				int j = e[i];
				cnt[j] += cnt[t];
				if ( -- d[j] == 0) q[ ++ tt] = j;
			}
		}
    }
}AC_tr;

int main()
{
    ...
    for (register int i = 1; i <= m; ++ i) printf("%d\n", AC_tr.cnt[AC_tr.ID[i]]); //此为输出
    return 0;
}
```
