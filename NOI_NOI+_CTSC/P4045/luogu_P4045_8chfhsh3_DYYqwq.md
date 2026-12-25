自然想到 AC 自动机，发现题目实际是让你在 AC 自动机上找出 $L$ 个点，而其中要求包括 $n$ 个模式串对应的点。

看到如此小巧玲珑的数据范围，我们直接状态压缩就可以了。不妨设 $dp_{i,j,s}$ 表示当前构造完成第 $i$ 位，身处 AC 自动机上的第 $j$ 位，而匹配的子串的状态为 $s$ 时的方案数。转移注意一个事，这个只能刷表，因为父亲找儿子很容易，但是儿子找父亲就困难了。容易想出方程：$dp_{i,j,k} \rightarrow dp_{i+1,son_j,s|S_{son_j}}$。其中 $S_i$ 表示 AC 自动机上第 $i$ 位包含的模式串状态，这个建树的时候预处理一下，连 fail 边的时候也需计算。答案即是 $\sum dp_{L,i,2^{n}-1}$。

关于输出具体解的问题，其实搞一个 `bool` 数组，和 $dp$ 数组长得一样，用于记录这种状态下是否有可能走到最后一步。进行 dfs，回溯的时候把所有子状态或起来即可。输出答案时再用另一个 dfs，通过看 `bool` 数组的 $0/1$ 进行具体方案统计和输出。

代码没什么细节，算是比较好写的。记得开 `long long`。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node
{
    int fail , son[27] , S;
}tr[110];
int L , n , cnt;
string s[11];
bool vis[30][110][1030] , flag[30][110][1030];
int dp[30][110][1030];
void insert(const string &s , int id)
{
    int p = 0;
    for(auto c : s)
    {
        if(tr[p].son[c - 'a'] == 0) tr[p].son[c - 'a'] = ++ cnt;
        p = tr[p].son[c - 'a'];
    }
    tr[p].S |= (1 << (id - 1));
}
void build()
{
    queue<int> q;
    for(int i = 0 ; i < 26 ; i ++) if(tr[0].son[i]) q.push(tr[0].son[i]) , tr[tr[0].son[i]].fail = 0;
    while(!q.empty())
    {
        int u = q.front(); q.pop();
        for(int i = 0 ; i < 26 ; i ++)
        {
            int &v = tr[u].son[i];
            if(not v) v = tr[tr[u].fail].son[i];
            else tr[v].fail = tr[tr[u].fail].son[i] , tr[v].S |= tr[tr[v].fail].S , q.push(v); 
        }
    }
}
bool dfs1(int i , int j , int s)
{
	if(vis[i][j][s] == true) return flag[i][j][s];
	vis[i][j][s] = true;
	if(i == L)
		return flag[i][j][s] = (s == (1 << n) - 1);
	for(int k = 0 ; k < 26 ; k ++) flag[i][j][s] |= dfs1(i + 1 , tr[j].son[k] , s | tr[tr[j].son[k]].S);
	return flag[i][j][s];
}
char T[110];
void dfs2(int i , int j , int s)
{
	if(i == L)
	{
		cout << T << "\n";
		return;
	}
	for(int k = 0 ; k < 26 ; k ++)
	{
		if(flag[i + 1][tr[j].son[k]][s | tr[tr[j].son[k]].S])
			T[i] = k + 'a' , dfs2(i + 1 , tr[j].son[k] , s | tr[tr[j].son[k]].S);
	}
}
signed main()
{
    scanf("%lld%lld" , &L , &n);
    for(int i = 1 ; i <= n ; i ++) cin >> s[i] , insert(s[i] , i);
    build();
    dp[0][0][0] = 1;
    for(int i = 0 ; i < L ; i ++) for(int j = 0 ; j <= cnt ; j ++) for(int s = 0 ; s < (1 << n) ; s ++) for(int k = 0 ; k < 26 ; k ++) dp[i + 1][tr[j].son[k]][s | tr[tr[j].son[k]].S] += dp[i][j][s];
    int ans = 0;
    for(int i = 0 ; i <= cnt ; i ++) ans += dp[L][i][(1 << n) - 1];
    printf("%lld\n" , ans);
    if(ans <= 42) dfs1(0 , 0 , 0) , dfs2(0 , 0 , 0);
	return 0;
}
```
