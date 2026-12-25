看到其他前辈提到了使用树上倍增求长度为一半的失配回文后缀串 ，提供一种不带对数时间的做法：从根节点开始沿着失配边的反向边（也就是深度小的指向深度大的）进行深度优先搜索，经过节点时以这个点所代表的回文**长度**作为数组下标，记录下这个点所代表的的回文的 **$f$ 值**，方便其子树进行常数时间查询。回溯离开点时**销毁记录**。这样做的话，数组中记录的所有信息都是**树根到当前节点的路径**上的信息。

整体思路没什么大差别，就是建立回文自动机，求出每个字符为右端点的最长回文子串以及所有回文子串的最长后缀回文子串。然后利用 **失配边的反向边建树**，利用上面说的方法在树上遍历一遍即可求出回文树上所有点所代表的回文串的 $f$ 值。最后在回文树上自底向上（不是编译原理的自底向上，是树上的）求出答案。考虑到如果两个回文树上节点互为祖先和后代，那么后代的编号一定更大，以及每个回文出现的次数等于他作为某些字符为右端点的最长回文串出现的次数，加上他的失配树上的后代，也就是通过若干次失配转移能够变成他的回文串出现的次数。所以处理完编号大的回文串后，将这个回文串的出现次数累加到他的最长失配后缀回文串上去即可。当然你是树上高手直接写树上深度优先搜索也很好写~

```cpp
void dfs(ll x)
{
    if(len[x]>=0)bj[len[x]]=x;// 别忘了有个根节点的长度是负一
    if(len[x]==1)ans[x]=1;
    else
    {
        if(bj[(len[x]+1)>>1])ans[x]=ans[bj[(len[x]+1)>>1]]+1;
        else ans[x]=1;// 如果是回文但半长后缀（也就是前缀）不是回文的话也是一别忘了
    }
    for(ll i=0;i<e[x].size();i++)dfs(e[x][i]);
    if(len[x]>=0)bj[len[x]]=0;
}
```

再贴一下完整代码吧:

```cpp
#include<bits/stdc++.h>
#define MOD 1000000007
#define ll long long
#define ull unsigned long long
using namespace std;
ll n,son[300006][26],len[300006],fail[300006],dp[300006],lo[300006],dep[300006],last,m;
ll bj[300006];
vector<ll>e[300006];
ll sz=-1,p;
string s;
ll node(ll l)
{
    sz++;
    memset(son[sz],0,sizeof(son[sz]));
    len[sz]=l;
    fail[sz]=0;
    dep[sz]=0;
    return sz;
}
ll getfail(ll x)
{
    while(s[p-len[x]-1]!=s[p])
    {
        x=fail[x];
    }
    return x;
}   
void ins(char x)
{
    p++;
    ll now=getfail(lo[p-1]);
    if(!son[now][x-'a'])
    {
        ll y=node(len[now]+2);
        fail[y]=son[getfail(fail[now])][x-'a'];
        e[fail[y]].push_back(y);
        son[now][x-'a']=y;
        dep[y]=dep[fail[y]]+1;
    }
    lo[p]=son[now][x-'a'];
}
ll answer[31];
ll ans[300006],cnt[300006];
void dfs(ll x)
{
    if(len[x]>=0)bj[len[x]]=x;
    if(len[x]==1)ans[x]=1;
    else
    {
        if(bj[(len[x]+1)>>1])ans[x]=ans[bj[(len[x]+1)>>1]]+1;
        else ans[x]=1;
    }
    for(ll i=0;i<e[x].size();i++)dfs(e[x][i]);
    if(len[x]>=0)bj[len[x]]=0;
}
int main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    cin>>s;
    s="$"+s+"#";
    p=0;
    node(0);
    node(-1);
    fail[0]=1;
    e[1].push_back(0);
    dep[1]=0;
    dep[0]=0;
    lo[0]=0;
    memset(bj,0,sizeof(bj));
    for(ll i=1;i<=n;i++)// 建立回文自动机
    {
        ins(s[i]);
        cnt[lo[p]]++;
    }
    dfs(1);
    for(ll i=sz;i>=2;i--)// 倒序枚举树上节点
    {
        answer[ans[i]]+=cnt[i];
        cnt[fail[i]]+=cnt[i];// 传递计数给更短的回文后缀
    }
    for(ll i=1;i<=m;i++)cout<<answer[i]<<' ';
}
```
