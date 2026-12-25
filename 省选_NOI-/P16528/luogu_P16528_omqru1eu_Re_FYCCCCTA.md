### [P16528 [THUPC 2026 决赛] 零叉零寺](https://www.luogu.com.cn/problem/P16528)

---

首先我们有贪心策略：对于每个 $a_i$，要寻找与 $a_i$ 最近且异或 $<m$ 的数配对。基于此我们有一个简单的 01-trie 的做法，但这样时空复杂度双双[爆掉](https://www.luogu.com.cn/record/279498731)。

上面算法的瓶颈在于我们刻画 $a\oplus b<m$ 的方式不好。思考如何优秀地刻画这一点：设 $k=\lfloor \log m \rfloor$，即 $m$ 的最高位，则：

- 如果 $a,b$ 在比 $k$ 高的位置上相同，则它们一定满足 $a\oplus b\red\le m$。因而我们把数字分组，$x$ 的组数为 $\lfloor \frac x{2^{k+1}}\rfloor$。$a\oplus b<m$ 首先要满足 $a,b$ 同组。

- 考虑如何做到严格小于。我们考虑只维护当前最后一个配对了的数之后的数字，如果某两个数 $b,b'$ 和 $a_i$ 同组，且 $b\oplus a_i=b'\oplus a_i=m$，则满足 $b=b'$，它俩一定会在考虑 $a_i$ 之前被配对！于是我们有与 $a_i$ 同组的数中只会有一个和它异或等于 $m$。从而我们在一组中维护两个不同数字即可，其中总有一个与 $a_i$ 异或值小于 $m$！

---

:::success[代码]
```cpp line-numbers
const int N=5e6+5;
const int M=1e8+5;
int m,Lst[M>>1][2];
int main(){
#ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
#endif
    int n; io>>n>>m;
    int k=__lg(m);
    vector<int> cur;
    FOR(i,1,n){
        int a; io>>a; cur.psbk(a);
        int msk=a>>k;
        int &lst1=Lst[msk>>1][0], &lst2=Lst[msk>>1][1];
        bool fl=0;
        if(lst1) fl=(lst1^a)<m;
        if(!fl&&lst2) fl=(lst2^a)<m;
        if(fl){
            io<<'Y';
            for(int j:cur) Lst[j>>(k+1)][0]=Lst[j>>(k+1)][1]=0;
            cur.clear();
        }else{
            if(!lst1) lst1=a;
            else if(!lst2) lst2=a;
            io<<'N';
        }
    }
    return 0;
}
```
:::
