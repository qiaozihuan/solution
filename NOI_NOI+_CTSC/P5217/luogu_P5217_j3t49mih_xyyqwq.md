## Description

维护一个文本编辑器，这个文本编辑器支持以下操作：
 - $\texttt{I x c}$，在第 $x$ 个字母后面插入一个 $c$。
 - $\texttt{D x}$，删除第 $x$ 个字母。
 - $\texttt{R x y}$，反转当前文本中的区间 $[x,y]$。
 - $\texttt{P x}$，输出初始文本中第 $x$ 个字母在当前文本中的位置。特别地，若不存在，输出 $0$。
 - $\texttt{T x}$，输出当前文本中第 $x$ 个字母。
 - $\texttt{Q x y}$，输出当前文本中区间 $[x,y]$ 内出现过的字母的种类数。

对于 $100\%$ 的数据，$1 \le n,m \le 10^5$，文本涉及的字母仅包含小写字母。

## Solution

看就是一道平衡树，翻了下题解发现没几个写 Splay 的，来发个。
- 对于 $\texttt{I x c}$ 操作，就是 Splay 的基础插入。
- 对于 $\texttt{D x}$ 操作，就是 Splay 的删除
- 对于 $\texttt{R x y}$ 操作，就是文艺平衡树的操作，将 $x - 1$ 转到根，$y+1$ 挂到 $x$ 的右子树下面，$y+1$ 的左子树就是 $x \sim y$ 这段区间，打上标记即可。
- 对于 $\texttt{P x}$ 操作，将原序列中的数在 Splay 中的结点编号存起来，记为 $pos_x$, 询问的时候将根到 $pos_x$ 的结点的标记下传，然后把 $pos_x$ 转到根节点，它左子树的结点个数加上自己就是答案。
- 对于 $\texttt{T x}$ 操作，把 $x-1$ 转到根，$x+1$ 挂到 $x-1$ 的下面，$x+1$ 的左子树就是 $x$。
- 对于 $\texttt{Q x y}$ 操作，由于只有 $26$ 个字母，所以可以状态压缩维护，其余与 $\texttt{R x y}$ 步骤一样。

还有一些实现细节，由于直接 $1 \sim n$ 存会有一些边界问题，所以可以在前后加两个哨兵，注意这样前面的所有操作的 $x,y$ 都要加一。对于反转操作来说，使用在下传标记的时候反转可能会出错，具体实现可以看代码。

## Code
```cpp
const int N = 100010;

int n, m;
char str[N];

struct Node
{
	int s[2], v, p;
	int cnt, Size, rev; //cnt表示状态压缩
}tr[N * 2]; //注意还有 100000 次插入
int root, idx;
int pos[N];

void pushup(int u)
{
	tr[u].Size = tr[tr[u].s[0]].Size + tr[tr[u].s[1]].Size + 1;
	tr[u].cnt = tr[tr[u].s[0]].cnt | tr[tr[u].s[1]].cnt | (~tr[u].v ? (1 << tr[u].v) : 0);
}

void push_rev(int u)
{
	swap(tr[u].s[0], tr[u].s[1]);
	tr[u].rev ^= 1;
}

void pushdown(int u) //打标记
{
	if (tr[u].rev)
	{
		push_rev(tr[u].s[0]), push_rev(tr[u].s[1]);
		tr[u].rev = 0;
	}
}

void rotate(int x)
{
	int y = tr[x].p, z = tr[y].p;
	int k = tr[y].s[1] == x;
	tr[z].s[tr[z].s[1] == y] = x, tr[x].p = z;
	tr[y].s[k] = tr[x].s[k ^ 1], tr[tr[x].s[k ^ 1]].p = y;
	tr[x].s[k ^ 1] = y, tr[y].p = x;
	pushup(y), pushup(x);
}

void splay(int x, int k)
{
	while (tr[x].p != k)
	{
		int y = tr[x].p, z = tr[y].p;
		if (z != k)
			(tr[y].s[1] == x) ^ (tr[z].s[1] == y) ? rotate(x) : rotate(y);
		rotate(x);
	}
	if (!k) root = x;
}

int get_k(int k)
{
	int u = root;
	while (u)
	{
		pushdown(u);
		if (k <= tr[tr[u].s[0]].Size) u = tr[u].s[0];
		else if (k == tr[tr[u].s[0]].Size + 1) return u;
		else k -= tr[tr[u].s[0]].Size + 1, u = tr[u].s[1];
	}
	return -1;
}

int get(int x, int p)
{
	idx ++ ;
	tr[idx].v = x, tr[idx].p = p;
	tr[idx].cnt = 1 << x, tr[idx].Size = 1;
	return idx;
}

int build(int t, int l, int r) //建树
{
	if (l > r) return 0;
	int mid = l + r >> 1;
	int x = ++ idx;
	if (mid > 0 && mid < n + 1) pos[mid] = x;
	if (mid > 0 && mid < n + 1) tr[x].v = str[mid] - 'a', tr[x].cnt = (1 << tr[x].v);
	else tr[x].v = -1, tr[x].cnt = 0; //对于哨兵，没有贡献
	tr[x].p = t;
	tr[x].s[0] = build(x, l, mid - 1); tr[x].s[1] = build(x, mid + 1, r);
	pushup(x); return x;
}

void insert(int x, int v)
{
	int y = get_k(x + 2); x = get_k(x + 1); //注意由于哨兵的存在所有端点都得加 1，下同
	splay(x, 0), splay(y, x);
	tr[y].s[0] = get(v, y);
	pushup(y), pushup(x); //不要忘记修改信息
}

void remove(int x)
{
	int y = get_k(x + 2); x = get_k(x);
	splay(x, 0), splay(y, x);
	tr[tr[y].s[0]].v = -1; tr[y].s[0] = 0;
	pushup(y), pushup(x);
}

void reverse(int l, int r)
{
	int y = get_k(r + 2), x = get_k(l);
	splay(x, 0), splay(y, x);
	push_rev(tr[y].s[0]);
}

void update(int x) //将 x 到根的结点下传标记，注意要用栈来实现
{
	if (x != root) update(tr[x].p);
	pushdown(x);
}

int count(int x)
{
	int ret = 0;
	while (x) { ret ++ ; x &= x - 1; }
	return ret;
}

void write(int u) //输出序列，调试用
{
	pushdown(u);
	if (tr[u].s[0]) write(tr[u].s[0]);
	if (tr[u].v != -1) printf("%c ", tr[u].v + 'a');
	if (tr[u].s[1]) write(tr[u].s[1]);
}

int main()
{
	scanf("%d%d\n", &n, &m);
	scanf("%s", str + 1);
	root = build(0, 0, n + 1);
	while (m -- )
	{
		char op[2];
		scanf("%s", op);
		
		if (*op == 'I')
		{
			int x; char y;
			scanf("%d %c", &x, &y);
			insert(x, y - 'a');
		}
		else if (*op == 'D')
		{
			int x;
			scanf("%d", &x);
			remove(x);
		}
		else if (*op == 'R')
		{
			int l, r;
			scanf("%d%d", &l, &r);
			reverse(l, r);
		}
		else if (*op == 'T')
		{
			int x; scanf("%d", &x);
			int y = get_k(x + 2); x = get_k(x);
			splay(x, 0), splay(y, x);
			printf("%c\n", (char)(tr[tr[y].s[0]].v + 'a'));
		}
		else if (*op == 'Q')
		{
			int l, r;
			scanf("%d%d", &l, &r);
			int y = get_k(r + 2), x = get_k(l);
			splay(x, 0), splay(y, x);
			printf("%d\n", count(tr[tr[y].s[0]].cnt));
		}
		else if (*op == 'P')
		{
			int x;
			scanf("%d", &x);
			if (tr[pos[x]].v == -1) puts("0");
			else 
			{
				update(pos[x]);
				splay(pos[x], 0);
				printf("%d\n", tr[tr[root].s[0]].Size); //由于加了 0 号点这个哨兵，所以要减 1，与加上 x 刚好抵消。
			}
		}
	}
	return 0;
}
```
