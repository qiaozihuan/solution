小清新数位分治。

首先尝试构造一个答案的上界，容易发现当 $N=102345678900000$ 时，无论给出什么样的数列都符合条件。也就是说，当一个数大于 $16$ 位时不可能成为答案。

考虑枚举第一个数的最低位是什么。由此，我们可以推出所有位置最低位的值，并判断哪些已经满足了条件。  
在这个基础上，忽略掉所有数的最后一位，那么以每 $10$ 个数字分段，一段内的数字除最后一位外都相同。把它们的限制合并，当成一个数来看，问题规模缩小为原来的 $\frac{1}{10}$。递归计算即可。

对这个看起来很暴力的做法分析时间复杂度，根据主定理有 $10T(\frac{n}{10})+\mathcal{O}(n)=\mathcal{O}(n \lg n)$。

实现上，注意前导 $0$ 和进位的特判。

```cpp
#define int long long
const int N=1e5+5,M=10,inf=1e17;
int n,a[N];
int solve(int dep,vector<bitset<M>> t,int ld)
{
    if(!t.size()) return ld;
    if(dep+t[0].count()>16) return inf;
    int ans=inf;
    if(t.size()==1)
    {
        vector<int> nw;
        for(int i=0;i<10;i++) if(t[0][i]) nw.push_back(i);
        if(!nw.size()) return ld;
        if(nw.size()==1&&nw[0]==0) return 10;
        else
        {
            if(nw[0]==0) swap(nw[0],nw[1]); 
            int res=0;
            for(auto x:nw) res=(res*10)+x;
            return res;
        }
    }
    for(int i=0;i<=9;i++)
    {
        vector<bitset<M>> nxt;
        int l=i; bool fg=0;
        for(int j=0;j<t.size();j++)
        {
            bitset<M> nw;
            for(int k=j;k<t.size();k++,l=(l+1)%10)
            {
                bitset<M> qwq=t[k];
                if(l==0&&qwq[l]) fg=1;
                if(qwq[l]) qwq[l]=0;
                nw|=qwq;
                if(l==9||k+1==t.size()) {j=k,l=(l+1)%10;break;}
            }
            nxt.push_back(nw);
        }
        ans=min(ans,solve(dep+1,nxt,fg)*10+i);
    }
    return ans;
}

signed main()
{
    n=read();
    for(int i=1;i<=n;i++) a[i]=read();
    vector<bitset<M>> st;
    for(int i=1;i<=n;i++)
    {
        bitset<M> nw;
        nw[a[i]]=1;
        st.push_back(nw);
    }
    int ans=solve(1,st,0);
    printf("%lld\n",ans);
    return 0;
}
```
