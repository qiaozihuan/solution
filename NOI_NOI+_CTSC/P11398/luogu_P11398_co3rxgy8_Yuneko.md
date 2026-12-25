# 题目链接

[P11398 众数](https://www.luogu.com.cn/problem/P11398)

# 解题思路 & 参考代码

考虑我们静态序列怎么做。

由于只需要一个后缀查，考虑分成 $\sqrt{n}$ 块，预处理最后 $i$ 个块的众数出现次数以及众数的值是什么，容易做到 $O(\sum k)$ 的复杂度。

那么带修也同样容易维护，时间复杂度为 $O((n+m)\sqrt{n} + \sum k)$。

考虑倍增分块，从后往前块长分别为 $2^0,2^1,2^2,\dots$，这样只会有 $\log n$ 块，此时时间复杂度为 $O((n+m) \log n + \sum k)$，可以通过本题。

:::info[参考代码]
```cpp
ll n,m;
ll E;
ll a[400010],b[400010];
ll d[400010][20];
ll c[400010];
ll L[20],R[20];
pii maxn[400010]/*众数*/,ans[400010];
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>n>>m;
    forl(i,1,n)
        cin>>a[i]>>b[i];
    E=__lg(n);
    forr(i,E-1,0)
    {
        if(i==E-1)
            R[i]=n;
        else
            R[i]=L[i+1]-1;
        if(!i)
            L[i]=1;
        else
            L[i]=R[i]-pw(E-1-i);
    }
    forl(i,0,E-1)
    {
        if(i)
            forl(j,1,n)
                d[j][i]=d[j][i-1];
        forl(j,L[i],R[i])
            d[b[j]][i]+=a[j];
        maxn[i]=maxn[i-1];
        forl(j,L[i],min(R[i],n))
            if(d[b[j]][i]>maxn[i].x || (d[b[j]][i]==maxn[i].x && b[j]>maxn[i].y))
                maxn[i]={d[b[j]][i],b[j]};
    }
    forl(_,1,m)
    {
        ll opt,x,y;
        cin>>opt;
        if(opt==1)
        {
            cin>>x>>y;
            a[x]+=y;
            forl(i,0,E-1)
            {
                if(R[i]>=x)
                    d[b[x]][i]+=y;
                if(d[b[x]][i]>maxn[i].x || (d[b[x]][i]==maxn[i].x && b[x]>maxn[i].y))
                    maxn[i]={d[b[x]][i],b[x]};
            }
        }
        else
        {
            ll q;
            cin>>q;
            forr(i,E-1,0)
            {
                if(i>=1)
                    ans[R[i-1]]=maxn[i-1];
                forl(j,L[i],R[i])
                    c[b[j]]=d[b[j]][i-1];
                forl(j,L[i],R[i])
                {
                    ans[j]=ans[j-1];
                    c[b[j]]+=a[j];
                    if(c[b[j]]>ans[j].x || (c[b[j]]==ans[j].x && b[j]>ans[j].y))
                        ans[j]={c[b[j]],b[j]};
                }
                forl(j,L[i],R[i])
                    c[b[j]]=0;
                ll pd=0;
                forr(j,R[i],L[i])
                {
                    q^=a[j]*ans[j].y;
                    if(!q)
                    {
                        pd=1;
                        cout<<n-j+1<<endl;
                        break;
                    }
                }
                if(pd)
                    break;
            }
        }
    }
}
```
:::
