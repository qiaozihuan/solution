做了好几道 ROI 的 DP 题，总算没看题解切了一道，发篇题解纪念一下。

大致题意：有 $n$ 次庆典，第 $i$ 次庆典的时间是 $X_i$，$X_i$ 严格单调递增。有 $S$ 组参数 $KL, KR, ML, MR$，对于每组参数，需要给每次庆典分配类型 $1$ 或 $2$，相邻两次 $1$ 庆典的时间差需要在 $[KL,KR]$ 之间，相邻两次 $2$ 庆典的时间差需要在 $[ML,MR]$ 之间，一种分配方案的代价为相邻且类型相同的庆典对个数。求一种代价最小的分配方案，使得它至少满足 $S$ 组参数中的一组。

首先 $S$ 组参数之间没有关系，我们可以对于每一组独立做，最后取代价最小的方案即可，只需要每组时间复杂度做到 $O(n)$，总时间复杂度 $O(Sn)$ 可以通过。

像这种把序列染成两种颜色，颜色段之间有贡献的 DP 题，为了避免再记一维 $lst$ 表示上一个颜色段的结尾，我们可以记状态 $f_i$ 为令 $i$ 为某段颜色段开头，$i$ 之前的最小代价。统计答案时，只需枚举 $i$，令 $i$ 为最后一个颜色段的开头，简单计算一下就可以了。类似的题还有 [[CSP-S 2024] 染色](https://www.luogu.com.cn/problem/P11233)，[P15252 [NOSOI R1] Square Sequence](https://www.luogu.com.cn/problem/P15252)。

考虑到两种颜色是有差别的，我们用两个数组 $f21$ 和 $f12$ 来记录状态，$f21_i$ 表示 $i$ 填 $1$，$i-1$ 填 $2$，$i$ 之前的最小代价，$f12$ 同理，这样命名比较形象。考虑转移，现在计算 $f12_i$，枚举 $j$ 作为上一段的开头，则必然由 $f21_j$ 转移过来，不难写出转移方程：

$$f12_i=\min\{f21_j+i-1-j\}$$

$f21$ 的转移稍微修改一下就好了。这里，$j$ 除了要满足 $1\le j<i$ 之外，还需要满足 $ML\le X_i-X_{j-1}\le MR$，且 $[j,i-1]$ 之间相邻两次庆典的时间差均在 $[KL,KR]$ 之间。这个可以使用 ST 表查询 $X_i-X_{i-1}$ 的 RMQ，也可以处理出所有极长的满足条件的连续段，把同一段里的元素标上相同的编号，若 $j+1$ 和 $i-1$ 的编号相同，则这段区间是满足条件的。前者时间空间多个 $O(n\log n)$；后者每组参数都要处理一遍，时间复杂度 $O(Sn)$，空间复杂度 $O(n)$；但二者 DP 过程的复杂度没有差别。

上式暴力转移是 $O(n^2)$ 的，可以拿到 $60$ 分的高分。优化比较朴素，单调队列即可，第一个条件就是滑动窗口，第二个条件直接把不符合条件的队头弹出即可，因为如果这个 $j$ 和 $i$ 不满足第二个条件，那对于 $i$ 之后的点也一定和 $j$ 不满足这个条件，所以没有问题。

实现时，由于 $j=1$ 比较特殊，可以直接特判掉；统计答案时，记得考虑全部都是 $1$ 和全部都是 $2$ 的情况。输出方案的话，转移的时候记录一下前驱即可。$j=i-1$ 的时候，由于你判断的是 $[j+1,i-1]$ 的 $X_i-X_{i-1}$，会有 $j+1>i-1$，需要特判。单调队列什么的都需要开两个。

~~3.5k 小清新代码。~~

:::success[Code：]
```cpp
#include<bits/stdc++.h> // 11:24
using namespace std;
const int N=2e5+5,inf=0x3f3f3f3f;
int n,X[N],d[N];
int S,KL,KR,ML,MR;
int f12[N],f21[N],pre12[N],pre21[N],bel1[N],bel2[N],tot1,tot2;
int P,Q=inf;
bool ok(int t,int l,int r){
    if(t==1) return l>r||(l<=r&&bel1[l]&&bel1[l]==bel1[r]); // 1.判 l>r  2. 判两个都是0
    else return l>r||(l<=r&&bel2[l]&&bel2[l]==bel2[r]);
}
int plan[N];
int q12[N],head12,tail12,now12;
int q21[N],head21,tail21,now21;
int v12(int j){
    return f12[j]-1-j;
}
int v21(int j){
    return f21[j]-1-j;
}
void solve(int id){
    memset(f12,0x3f,sizeof(f12)); // 1:K 2:M
    memset(f21,0x3f,sizeof(f21));
    memset(pre21,0,sizeof(pre21));
    memset(pre12,0,sizeof(pre12));
    f12[1]=f21[1]=0;
    head12=head21=1;
    tail12=tail21=0;
    now12=now21=2;
    int ans=inf;
    for(int i=2;i<=n;i++){
        if(ok(1,2,i-1)){
            if(i-2<f12[i]) pre12[i]=1,f12[i]=i-2;
        }
        if(ok(2,2,i-1)){
            if(i-2<f21[i]) pre21[i]=1,f21[i]=i-2;
        }
        while(now21<i&&X[now21-1]<=X[i]-ML){ // 要判断now<i 不能把i放进去 不然pre[i]=i 更新方案的时候会死循环
            while(head21<=tail21&&v21(q21[tail21])>=v21(now21)) tail21--;
            q21[++tail21]=now21++;
        }
        while(head21<=tail21&&(X[q21[head21]-1]<X[i]-MR||!ok(1,q21[head21]+1,i-1))) head21++;
        if(head21<=tail21) f12[i]=v21(q21[head21])+i,pre12[i]=q21[head21];
        while(now12<i&&X[now12-1]<=X[i]-KL){
            while(head12<=tail12&&v12(q12[tail12])>=v12(now12)) tail12--;
            q12[++tail12]=now12++;
        }
        while(head12<=tail12&&(X[q12[head12]-1]<X[i]-KR||!ok(2,q12[head12]+1,i-1))) head12++;
        if(head12<=tail12) f21[i]=v12(q12[head12])+i,pre21[i]=q12[head12];
    }
    int enddyn,endpre;
    for(int i=2;i<=n;i++){
        if(ok(2,i+1,n)){
            if(f12[i]+(n-i)<ans){
                ans=f12[i]+(n-i);
                enddyn=2,endpre=i;
            }
        }
        if(ok(1,i+1,n)){
            if(f21[i]+(n-i)<ans){
                ans=f21[i]+(n-i);
                enddyn=1,endpre=i;
            }
        }
    }
    if(ok(2,2,n)){
        if(n-1<ans){
            ans=n-1;
            enddyn=2,endpre=1;
        }
    }
    if(ok(1,2,n)){
        if(n-1<ans){
            ans=n-1;
            enddyn=1,endpre=1;
        }
    }
    int now=n;
    if(ans<Q){
        Q=ans,P=id;
        while(endpre){
            for(int i=now;i>=endpre;i--) plan[i]=enddyn;
            now=endpre-1; //
            if(enddyn==1) endpre=pre21[endpre];
            else endpre=pre12[endpre];
            enddyn=3-enddyn;
        }
    }
}
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>X[i];
        d[i]=X[i]-X[i-1];
    }
    cin>>S;
    for(int t=1;t<=S;t++){
        cin>>KL>>KR>>ML>>MR;
        memset(bel1,0,sizeof(bel1)); // 
        memset(bel2,0,sizeof(bel2)); //
        tot1=tot2=0; //
        for(int i=2;i<=n;i++){ // 这两段要放 for 里面 要输入 KL KR ML MR
            if(d[i]>=KL&&d[i]<=KR){
                if(bel1[i-1]) bel1[i]=bel1[i-1];
                else bel1[i]=++tot1;
            }
        }
        for(int i=2;i<=n;i++){
            if(d[i]>=ML&&d[i]<=MR){
                if(bel2[i-1]) bel2[i]=bel2[i-1];
                else bel2[i]=++tot2;
            }
        }
        solve(t);
    }
    if(Q<inf){
        cout<<P<<' '<<Q<<'\n';
        for(int i=1;i<=n;i++) cout<<plan[i];
        cout<<'\n';
    }else cout<<"0\n";
    return 0;
} // 14:43
```
:::
