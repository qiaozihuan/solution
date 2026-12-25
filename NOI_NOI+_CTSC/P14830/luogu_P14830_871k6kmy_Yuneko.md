# 题目链接

[P14830 [THUPC 2026 初赛] 回响形态](https://www.luogu.com.cn/problem/P14830)

# 解题思路 & 参考代码

显然有性质：若 $s_{l1 \sim r1} = s_{l2 \sim r2}$，则 $k = \displaystyle\dfrac{l1+r2}{2}$ 会被造成一次贡献。

现在给定了 $k$，我们考虑先截取 $s$ 有用的串后对 $s$ 翻转，设翻转后的串为 $t$，然后我们发现，若有 $s_{l \sim r} = t_{l \sim r}$，则在原串中这两个就是一对 border。

令 $p = [s_lt_ls_{l+1}t_{l+1} \dots s_rt_r]$，考虑直接统计偶数长度的回文串，除了第一个最小造成贡献的串外都要再添加 $4$ 个字符才能满足回文，分讨一下中心即的点奇偶性即可。

时间复杂度 $O(nq)$。

:::info[参考代码]
```cpp
ll n,k,q,len;
char s[4000010],t[4000010],p[4000010],s1[4000010];
ll L[4000010];
void solve()
{
    cin>>n>>q>>s+1;
    forl(_,1,q)
    {
        cin>>k;
        forl(i,1,n)
            s1[i]=s[i];
        len=min(k-1,n*2-k+1);
        if(len!=k-1)
            reverse(s1+1,s1+1+n);
        forl(i,1,len)
            t[i*2-1]=s1[i];
        reverse(s1+1,s1+len+1);
        forl(i,1,len)
            t[i*2]=s1[i];
        len*=2;
        p[0]='?';
        forl(i,1,len)
            p[i*2-1]='#',
            p[i*2]=t[i];
        p[len*2+1]='#';
        p[len*2+2]='!';
        ll R=0,mid=0;
        forl(i,1,len*2+1)
        {
            if(i<=R)
                L[i]=min(L[mid*2-i],R-i+1);
            else
                L[i]=1;
            while(i+L[i]<=len*2+1 && p[i-L[i]]==p[i+L[i]])
                L[i]++;
            if(i+L[i]-1>R)
                mid=i,
                R=i+L[i]-1;
        }
        ll S=0;
        forl(i,1,len/2)
        {
            if(i%2)
                S+=(L[i*2+1]+2)/4;
            else
                S+=L[i*2+1]/4;
        }
        cout<<S<<endl;
    }
}
```
:::
