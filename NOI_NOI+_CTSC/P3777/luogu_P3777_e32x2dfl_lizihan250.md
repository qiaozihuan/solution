交互题。现有 $n$ 个物品，初始重量均为 $1$，价值构成了一个 $1$ 到 $n$ 的排列。每一轮询问可以进行至多 $w$ 次操作，每次操作给一个物品的重量加一。操作结束后，交互库会返回以 $w$ 为重量上限跑 01 背包选出来的物品。试实现以下四个功能：

- 找出全局价值最小值的位置。
- 找出全局价值最大值的位置。
- 比较两个物品的价值。
- 确定每个物品的价值。

非常有意思的题目，部分分设计启发性很强。

## 最小值

选择任意一个位置加一，容易发现，此时无论如何，一定最多只能选到 $n-1$ 个数且不论怎么选总是能选到 $n-1$ 个数。因此，唯一没有被选上的即为最小值。

询问次数为 $1$。

## 最大值

做出这部分题目就做完一半了。

如何证明 $A$ 比 $B$ 更大？如果 $A$ 的重量不小于 $B$，但最后选择了 $A$ 且没有选择 $B$，那说明 $A$ 一定大于 $B$。

由此，一个思路是每次将额外代价尽可能多的平均加到所有最大值的可能候选位置上，然后从中去掉没有被选上的，再进行下一轮。

模拟可得，第一轮给所有位置代价 $+1$，最终剩余 $50$ 个候选位置；第二轮给这 $50$ 个位置代价 $+2$，最终剩余 $25$ 个候选位置；第三轮给这 $25$ 个位置的代价 $+4$，最终剩余 $9$ 个候选位置；第四轮给这 $9$ 个位置的代价 $+11$，最终剩余恰好一个候选位置，这个位置就是最大值。

在 $n = 100, w = 100$ 的条件下，询问次数为 $4$。

## 比较

做出这部分题目就基本做完了。

沿用刚才的思路，考虑给要比较的两个位置的代价加上同一个值，其余位置不动。我们记这个加上的值为 $x$，两个被比较的数中较大的为 $p$，较小的为 $q$。

为了区分 $p$ 和 $q$，我们希望 $p$ 被取到，$q$ 不被取到。当固定 $x$ 时，若 $p$ 过小，则可能在 $q = 1$ 时 $p$ 不被取到；反之，若 $p$ 过大，则可能在 $q = p - 1$ 时 $q$ 也被取到。经过实验，得到对于每个 $x$，一定可以区分 $p$ 和 $q$ 的 $p$ 的区间：

| $x$ | $\min p$ | $\max p$ |
|:-:|:-:|:-:|
| $1$ | $2$ | $4$ |
| $2$ | $3$ | $10$ |
| $3$ | $6$ | $19$ |
| $4$ | $10$ | $31$ |
| $5$ | $15$ | $46$ |
| $6$ | $21$ | $64$ |
| $7$ | $28$ | $85$ |
| $8$ | $36$ | $100$ |

直接二分会发现刚好差一次。但实际上，这些区间并不是全都有用的。可以发现，只需要取 $x = 1$，$x = 2$，$x = 4$，$x = 7$ 和 $x = 8$ 五个区间即可覆盖所有的 $p$ 的可能取值。此时二分即可。

在 $n = 100, w = 100$ 的条件下，询问次数为 $3$。

## 全部值

Subtask 4 启发性不强就不单独做了。

考虑 Subtask 5，我们只能使用至多 $n$ 次进行排序。为达成这一点，我们可以考虑将整个过程视为将（值域上）一个长为 $n$ 的段劈成 $n$ 个长为 $1$ 的段。在这个过程中，只要每次操作我们都能把一段劈成两段非空的段，就一定只要 $n-1$ 次。

为此，我们可以把每次需要处理的段中所有元素加上合适的相同的值，然后调用函数后将被选上的数归到较大的部分，没被选上的数归到较小的部分。这个合适的取值可以枚举得到。在题设条件下，该算法总是能正常运行。

在 $n = 100, w = 100$ 以及 $n = 100, w = 200$ 的条件下，询问次数为 $99$。

::::success[参考实现]
```cpp
#include<bits/stdc++.h>
using namespace std;
void playRound(int*,int*);
int minValue(int N, int W) {
    int b[N+5],p[N+5];
    for(int i=1;i<N;i++)
        b[i]=0;
    b[0]=1;
    playRound(b,p);
    if(p[0]<=1) return 0;
    for(int i=1;i<N;i++)
        if(p[i]==0) return i;
}

int maxValue(int N, int W) {
    int b[N+5],p[N+5];
    for(int i=0;i<N;i++)
        b[i]=1;
    playRound(b,p);
    for(int i=0;i<N;i++)
        b[i]=(p[i]>1)?2:0;
    playRound(b,p);
    for(int i=0;i<N;i++)
        b[i]=(p[i]>2)?4:0;
    playRound(b,p);
    for(int i=0;i<N;i++)
        b[i]=(p[i]>4)?11:0;
    playRound(b,p);
    for(int i=0;i<N;i++)
        if(p[i]>11) return i;
}

bool cmp(int N,int x,int s,int t)
{
    int b[N+5],p[N+5];
    for(int i=0;i<N;i++)
        b[i]=0;
    b[s]=x,b[t]=x;
    playRound(b,p);
    if((p[s]>b[s])&&(p[t]>b[t]))
    {
        if(x==4) return cmp(N,7,s,t);
        else return cmp(N,8,s,t);
    }
    else if((p[s]<b[s])&&(p[t]<b[t]))
    {
        if(x==4) return cmp(N,2,s,t);
        else return cmp(N,1,s,t);
    }
    return p[s]<b[s];
}
int greaterValue(int N, int W) {
    return cmp(N,4,0,1);
}
int ans[105],pos[105];
void solve(int N, int W, int l, int r, vector<int> nw)
{
    if(l==r)
    {
        ans[nw.front()]=l;
        pos[l]=nw.front();
        return;
    }
    int a[N+5],lena=0,ptra;
    int b[N+5],lenb=0,ptrb;
    for(int i=r;i>=l;i--)
        lenb++,b[lenb]=i;
    for(int i=N;i>r;i--)
        lena++,a[lena]=i;
    for(int i=l-1;i>=1;i--)
        lena++,a[lena]=i;
    int ch[N+5],res[N+5];
    for(int x=1;x*(r-l+1)<=W;x++)
    {
        int w=W;
        ptra=ptrb=0;
        while(ptrb<lenb&&w>=x+1)
            ptrb++,w-=x+1;
        while(ptra<lena&&w>=1)
            ptra++,w--;
        while(ptrb>0)
        {
            int sum=0;
            for(int i=1;i<=x+1&&ptra<lena;i++)
                ptra++,sum+=a[ptra];
            if(sum>=b[ptrb]) ptrb--;
            else break;
        }
        if(ptrb>0&&ptrb<lenb)
        {
            vector<int> high,low;
            for(int i=0;i<N;i++)
                ch[i]=0;
            for(int q:nw)
                ch[q]=x;
            playRound(ch,res);
            for(int q:nw)
            {
                if(res[q]>ch[q]) high.push_back(q);
                else low.push_back(q);
            }
            solve(N,W,l,l+lenb-ptrb-1,low);
            solve(N,W,r-ptrb+1,r,high);
            return;
        }
    }
}
void allValues(int N, int W, int *P) {
    vector<int> v;
    for(int i=0;i<N;i++)
        v.push_back(i);
    solve(N,W,1,N,v);
    for(int i=0;i<N;i++)
        P[i]=ans[i];
    return;
}
```
::::
