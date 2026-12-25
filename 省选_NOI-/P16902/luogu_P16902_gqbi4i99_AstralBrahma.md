比较神秘的一道题，居然被放到了我们模拟赛的 T1。

---

我们先思考 $B_i$ 这个是啥含义。假设说现在的 $A$ 数组已经确定了，我们考虑设 $L_i$ 表示对于 $i$ 这个位置，从 $i$ 开始向左走，第一个满足 $A_x<A_i$ 的位置，$R_i$ 同理，为从 $i$ 开始向右走，第一个满足 $A_x>A_i$ 的位置。那么就应该有 $B_i = (i-L_i)(R_i-i)$。

我们去考虑 $[l,r]$ 带来的效应。具体的，我们对着这个区间进行操作是，此时我们已经确定了左侧 $A_{l-1}$ 的值，并且保证了 $A_j \ge A_{l-1} \quad j \in [l,r]$。

我们令 $A_i = \min \{A_l,A_{l+1},\cdots,A_r \}$，其中这里的区间 $[l,r]$ 就是上述提及的。考虑 $A_i$ 和 $A_{l-1}$ 的关系。不难发现，只有两种，一种是 $A_i > A_{l-1}$，一种是 $A_i =A_{l-1}$，分类考虑一下。

如果说是 $A_i> A_{l-1}$，那么就说明此时我们不能再向左侧进行拓展了，即 $l=L_i$，我们考虑右侧。我们记录 $rig_i=R_i$，那么应该有：

$$(rig_i-i+1)(i-l+1)=B_i$$

然后考虑化简，不难发现有：

$$rig_i=\frac{B_i}{i-l+1}+(i-1)$$

就代表比当前 $A_i$ 更小的点在 $(i-1)+\frac{B_i}{i-l+1}+1$ 这个位置。

类似的，如果说 $A_i=A_{l-1}$，那么就代表此时的 $l$ 并不是 $L_i$，那么也就是说 $B_i > (i-l+1)(R_i-i+1)$。

注意到上述的点恰好构成了一条链。并且其中的数都是阶梯下降的。不难想到把这条链抽离出来，然后从右往左进行赋值。注意到这里有一个细节，我们无法确定所有的相同的点的位置，因此我们考虑在有相同的点的时候直接切断即可。

然后不难发现，这些点其实是把一个大的区间给分割成了多个小的区间。而这些小区间其实就是一模一样的子问题。

现在考虑如何赋值。很显然是考虑从右往左进行赋值，然后对于对于末尾有重的情况特殊处理一下即可。

---

分析一下时间复杂度，注意到本质上来说，每个点只会被经过一次，所以说整体的时间复杂度就是 $\cal O(n)$ 的。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=5e6+10;

ll n,B[MAXN],a[MAXN],pos[MAXN],rig[MAXN];
int top,stkL[MAXN],stkR[MAXN];
namespace yixing{
    inline void Main(){
        cin>>n;
        for (int i=1;i<=n;i++)cin>>B[i];
        a[0]=0,top=1;
        stkL[1]=1,stkR[1]=n;
        while (top){
            int l=stkL[top],r=stkR[top];
            top--;
            if (l>r)continue;
            int cnt=0,i=l;
            bool same=0;
            while (i<=r){
                ll lim=1ll*(i-l+1)*(r-i+1);
                pos[++cnt]=i;
                if (B[i]>lim){//A[i]=A[l-1]
                    rig[cnt]=r,same=1;
                    break;
                }
                ll len=B[i]/(i-l+1);
                ll nr=(i-1)+len;
                rig[cnt]=nr;
                if (nr>=r)break;
                i=nr+1;
            }
            int val=a[l-1];
            if (same)a[pos[cnt]]=val;
            else a[pos[cnt]]=val+1;
            for (int j=cnt-1;j>=1;j--)a[pos[j]]=a[pos[j+1]]+1;
            for (int j=1;j<=cnt;j++){
                int L=pos[j]+1,R=rig[j];
                if (L<=R)stkL[++top]=L,stkR[top]=R;
            }
        }
        for (int i=1;i<=n;i++)cout<<a[i]<<" ";
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    return 0;
}

```
