# 题目链接

[P5319 [BJOI2019] 奥术神杖](https://www.luogu.com.cn/problem/P5319)

# 解题思路 & 参考代码

设匹配到了 $n$ 个串，第 $i$ 个串的价值为 $a_i$，则此方案权值为：

$$\displaystyle\sqrt[n]{\prod_{i=1}^{n} a_i}$$

我们要让这个式子的权值最大。

直接做不好做，考虑 01 分数规划转为判定问题，设此时 check 答案为 $mid$，则需要满足：

$$\displaystyle\sqrt[n]{\prod_{i=1}^{n} a_i} \ge mid$$

考虑两边取对数，则有：

$$
\ln mid < \frac{1}{n} \sum_{i=1}^{n} \ln a_i \\

n\ln mid < \sum_{i=1}^{n} \ln a_i \\

0 < \sum_{i=1}^{n} (\ln a_i - mid) \\
$$

直接建立 AC 自动机后跑一个 dp 即可 check 是否合法，时间复杂度 $O(nmV_1V_2)$，其中 $V_1 = 10$ 为字符集大小，$V_2 = 50$ 为二分次数。

:::info[参考代码]
```cpp
ll n,m,k,x,tree[1510][10],c[1510],fail[1510];
db f[1510][1510],sum[1510];
string s1,s2;
pii g[1510][1510];
char ans[1510];
void insert(db x)
{
    ll nw=0;
    for(auto i:s2)
    {
        ll bit=i-'0';
        if(!tree[nw][bit])
            tree[nw][bit]=++k;
        nw=tree[nw][bit];
    }
    c[nw]++,sum[nw]+=x;
}
void build()
{
    queue<ll>q;
    forl(i,0,9)
        if(tree[0][i])
            q.push(tree[0][i]);
    while(!q.empty())
    {
        ll x=q.front();
        q.pop();
        sum[x]+=sum[fail[x]],c[x]+=c[fail[x]];
        forl(i,0,9)
        {
            if(tree[x][i])
                fail[tree[x][i]]=tree[fail[x]][i],
                q.push(tree[x][i]);
            else
                tree[x][i]=tree[fail[x]][i];
        }
    }
}
bool chk(db x)
{
    forl(i,0,k)
        sum[i]-=c[i]*x;
    forl(i,0,n)
        forl(j,0,k)
            f[i][j]=MLM;
    f[0][0]=0;
    forl(i,1,n)
        forl(j,0,k)
            if(f[i-1][j]>MLM)
                forl(l,0,9)
                    if(s1[i]=='.' || s1[i]-'0'==l)
                        if(Max(f[i][tree[j][l]],f[i-1][j]+sum[tree[j][l]]))
                            g[i][tree[j][l]]={j,l};
    forl(i,0,k)
        sum[i]+=c[i]*x;
    ll id=0;
    forl(i,1,k)
        if(f[n][i]>f[n][id])
            id=i;
    ll j=id;
    forr(i,n,1)
        ans[i]=g[i][j].y+'0',
        j=g[i][j].x;
    return f[n][id]>0;
}
void solve()
{
    cin>>n>>m>>s1;
    s1=' '+s1;
    forl(i,1,m)
        cin>>s2>>x,
        insert(log(x));
    build();
    db L=0,R=log(1e9+10);
    forl(_,1,50)
    {
        db Mid=(L+R)/2.0;
        if(chk(Mid))
            L=Mid;
        else
            R=Mid;
    }
    chk(L);
    forl(i,1,n)
        cout<<ans[i];
    cout<<endl;
}
```
:::
