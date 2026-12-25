来个 SA 题解吧。

我们先倍增求出后缀数组和 $height$ 数组。显然答案对应的子串必然为某两个后缀的 $lcp$，否则我们可以使用调整法试答案更大。

因为 $lcp(sa_i,sa_j)=\min_{k=i+1}^{j}lcp(sa_{k-1},sa_k)$，而后者正是 $height$ 数组。

我们可以枚举每个 $height_i$ 并查询对应子串的出现次数来计算答案。具体的，我们求出 $height$ 数组后利用单调栈对每个 $i$ 处理出包含 $i$ 最长的区间 $[l,r]$，使得 $\forall j\in[l,r],height_j\leq height_i$，这样就能统计子串的出现次数。

使用倍增求后缀数组复杂度为 $O(n\log n)$。

代码：
```cpp
void solve()
{
    string s;
    cin>>s;
    int n=s.size(),m=300;
    s=' '+s;
    vector<int>rk(n+10<<1),lst(n+10<<1),sa(n+10),cnt(m+10),id(n+10);
    for(int i=1;i<=n;++i)
        ++cnt[rk[i]=s[i]];
    partial_sum(all(cnt),cnt.begin());
    for(int i=n;i;--i)
        sa[cnt[rk[i]]--]=i;
    for(int h=1;;h<<=1)
    {
        int cur=0;
        for(int i=n-h+1;i<=n;++i)
            id[++cur]=i;
        for(int i=1;i<=n;++i)
            if(sa[i]>h)
                id[++cur]=sa[i]-h;
        cnt.assign(m+10,0);
        for(int i=1;i<=n;++i)
            ++cnt.at(rk[i]);
        partial_sum(all(cnt),cnt.begin());
        for(int i=n;i;--i)
            sa[cnt.at(rk[id[i]])--]=id[i];
        swap(rk,lst);
        m=0;
        for(int i=1;i<=n;++i)
            if(lst[sa[i]]==lst[sa[i-1]]&&lst[sa[i]+h]==lst[sa[i-1]+h])
                rk[sa[i]]=m;
            else
                rk[sa[i]]=++m;
        if(n==m)
            break;
    }
    vector<int>height(n+10);
    for(int i=1,k=0;i<=n;++i)
    {
        if(k)
            --k;
        if(rk[i]==1)
            continue;
        while(s[i+k]==s[sa[rk[i]-1]+k])
            ++k;
        height[rk[i]]=k;
    }
    vector<int>L(n+10),R(n+10);
    stack<int>stk;
    stk.push(0);
    height[0]=height[n+1]=-1;
    for(int i=1;i<=n;++i)
    {
        while(height[stk.top()]>=height[i])
            stk.pop();
        L[i]=stk.top();
        stk.push(i);
    }
    stk=stack<int>({n+1});
    for(int i=n;i;--i)
    {
        while(height[stk.top()]>=height[i])
            stk.pop();
        R[i]=stk.top();
        stk.push(i);
    }
    ll ans=0;
    for(int i=1;i<=n;++i)
        dmax(ans,1LL*height[i]*(R[i]-L[i]));
    cout<<ans<<endl;
}
```
