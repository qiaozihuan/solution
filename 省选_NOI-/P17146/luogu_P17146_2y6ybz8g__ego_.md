赛时小号过了。

## 题意

给定长度为 $n$ 的数组 $A$，$q$ 次询问，每次给出两个整数 $L$ 和 $R$ （$1 \le L \le R \le n$）。你可以在下标从 $L$ 到 $R$ 的这些数中任意选取若干个（可以不选），设所选数的异或和为 $X$，然后令 $Z = K \mid X$。对于每个询问，求能得到的最大 $Z$ 值。

## 思路

核心问题有两个：一是快速得到区间内所有数能异或出的所有可能值，二是在这些可能值里找一个使 $K \mid X$ 最大的 $X$。

::::info[解决第一个问题]
我们解决第一个问题用**可持久化线性基解决**。普通线性基只能管前缀，但这题要查询任意区间。做法是在每个位置维护一个线性基，每个基向量额外记录它来自哪个下标。插入时如果某个位已经有基向量，保留位置更靠后的那个，把旧的换下去继续往下消。这样查询区间 $[L,R]$ 时，只需要取第 $R$ 个版本的线性基里位置不小于 $L$ 的基向量，它们张成的空间就是区间 $[L,R] $ 的线性基。
::::

::::info[解决第二个问题]

我们解决第二个问题，$K \mid X$ 要最大，
$K$ 中已经是 $1$ 的位不用管，只需要尽量让 $K$ 中是 $0$ 的位被 $X$ 填成 $1$。所以把 $K$ 取反得到一个掩码，只保留 $K$ 为 $0$ 的那些位，然后把区间线性基里的每个基向量都跟这个掩码按位与一下，再在这个新基上做高位到低位的贪心，每次异或能让答案变大的就异或。最后把贪心结果和 $K$ 按位或输出。

::::

## 赛时代码

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

struct L{
    int b[31], p[31];
    void ins(int x,int pos){
        for(int i=30;i>=0;i--){
            if(!(x>>i&1)) continue;
            if(!b[i]){ b[i]=x; p[i]=pos; return; }
            if(p[i]<pos){
                swap(b[i], x);
                swap(p[i], pos);
            }
            x ^= b[i];
        }
    }
};

L pre[10005];

int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int T;cin>>T;
    while(T--){
        int n,q,k;cin>>n>>q>>k;
        int a[10005];
        for(int i=1;i<=n;i++) cin>>a[i];
        memset(&pre[0],0,sizeof(pre[0]));
        for(int i=1;i<=n;i++){
            pre[i]=pre[i-1];
            pre[i].ins(a[i], i);
        }
        int mask=(1<<31)-1;
        int nk=(~k)&mask;
        while(q--){
            int l,r;cin>>l>>r;
            L cur; memset(&cur,0,sizeof(cur));
            for(int i=0;i<=30;i++){
                if(pre[r].p[i]>=l){
                    int v=pre[r].b[i]&nk;
                    cur.ins(v,0);
                }
            }
            int ans=0;
            for(int i=30;i>=0;i--){
                if((ans^cur.b[i])>ans) ans^=cur.b[i];
            }
            cout<<(k|ans)<<"\n";
        }
    }
    return 0;
}
```


## 附件

[doc.](https://baike.baidu.com/item/%E7%BA%BF%E6%80%A7%E5%9F%BA/19486160)。

[模板题 P3812](https://www.luogu.com.cn/problem/P3812)。
