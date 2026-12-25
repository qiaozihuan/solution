观察数据范围，发现 $k\le 30$。

题目给出的 $f(x)=f(y)+1$ 这个式子中 $y$ 的长度为 $x$ 的一半，所以 $f(x)$ 一定是 $O(\log n)$ 级别的。

考虑暴力递归求解，显然，对于每个字符串，如果能做到 快速判断其是否为回文，就可求出答案。

于是可以使用回文自动机，在 $fail$ 树上倍增即可判断回文，并且统计每个回文的出现次数。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+9;
int len[N],fail[N],tr[N][26];
string s;
int getfail(int x,int w)
{
    while(w-len[x]-1<0||s[w]!=s[w-len[x]-1])
    x=fail[x];
    return x;
}
int k,top=1;
int siz[N];
int ans[N];
int fa[N][26],lg[N];
int n;
int wei[N];
int getwei(int l,int r)
{
    int x=wei[r];
    for(int i=lg[n];i>=0;i--)
    {
        if(len[fa[x][i]]>=r-l+1)x=fa[x][i];
    }
    return x;
}
int f[N];
int dfs(int l,int r)
{
    int x=getwei(l,r);
    if(r-len[x]+1!=l) return 0;
    if(len[x]==1) return f[x]=1;
    if(len[x]<=0) return 0;
    if(f[x]!=-1) return f[x];
    return f[x]=dfs(l,r-len[x]/2)+1;
}
int main()
{
    memset(f,-1,sizeof(f));
    cin>>n>>k>>s;
    lg[0]=-1;
    for(int i=1;i<=n;i++)
    lg[i]=lg[i/2]+1;
    len[1]=-1;
    fail[0]=1;
    int now=0;
    for(int i=0;i<n;i++)
    {
        int c=s[i]-'a';
        now=getfail(now,i);
        if(!tr[now][c])
        {
            fail[++top]=tr[getfail(fail[now],i)][c];
            tr[now][c]=top;
            len[top]=len[now]+2;
        }
        now=tr[now][c];
        wei[i]=now;
        siz[now]++;
    }
    for(int i=0;i<=top;i++)
    fa[i][0]=fail[i];
    for(int i=1;i<=lg[n];i++)
    for(int j=1;j<=top;j++)
    fa[j][i]=fa[fa[j][i-1]][i-1];
    for(int i=top;i>=0;i--)
    siz[fail[i]]+=siz[i];
    for(int i=0;i<n;i++)
    {
        int r=i;
        int l=i-len[wei[i]]+1;
        dfs(l,r);
    }
    for(int i=0;i<=top;i++)
    ans[f[i]]+=siz[i];
    for(int i=1;i<=k;i++)
    cout<<ans[i]<<' ';
    return 0;
}
```

时间复杂度 $O(n\log^2n)$，空间复杂度 $O(n\log n+nc)$
