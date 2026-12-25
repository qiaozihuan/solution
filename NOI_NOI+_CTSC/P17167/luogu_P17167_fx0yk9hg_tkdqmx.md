本文默认计算机已经从左到右排好序。

首先考虑固定配对的计算机过后，怎样连接线缆更优，显然一定是左边的计算机往左走一段或者不走，右边的计算机往右走一段或者不走，然后连起来经过中间所有的塔。

现在令 $s_i$ 表示第 $i$ 台计算机左边的塔的数量，$l_i$ 和 $r_i$ 分别表示第 $i$ 台计算机往左往右走的最大贡献，那选定第 $i$ 和第 $j$ 台计算机（$i<j$）相连的答案就是 $l_i+r_j+f(s_j-s_i)-(a_j-a_i)$。

$s_i$ 是好求的，考虑 $l_i$ 和 $r_i$ 怎么求，发现如果 $i$ 向左走到了 $i-1$ 的左边，那么 $l_i$ 直接继承 $l_{i-1}$ 并加上中间的贡献即可，如果走到 $(a_{i-1},a_i)$ 就直接枚举中间的塔即可，排序后可以将这部分时间复杂度做到 $O(n+m)$。

然后可以有一个 $O(n^2)$ 的 DP，$f_{i,j}$ 表示考虑了前 $i$ 台计算机，还有 $j$ 台没有向右配对的答案，转移枚举每台计算机是向右还是向左配对，如果向右就加上 $l_i-f\times s_i+a_i$，向左就加上 $r_i+f\times s_i-a_i$，考虑如何优化，令最开始所有计算机都向左配对，那让一台计算机转为向右配对的贡献就是 $(l_i-f\times s_i+a_i)+(r_i+f\times s_i-a_i)$，问题转变为对于每个前缀 $i$，至少要选择 $\lceil\frac{i}{2}\rceil$ 台计算机，且总共选取 $\frac{i}{2}$ 台计算机的最优选择方案，开个大根堆，在每个必须选择的地方取出来最大的贡献即可，这部分复杂度 $O(n\log n)$。

所以总的复杂度为 $O(n\log n+m\log m +n+m+n\log n)=O(n\log n+m\log m)$，前面两项的复杂度是排序带上的，但是也可以用基排去掉，不过复杂度瓶颈不完全在这里，代码为了方便实现把塔和计算机一起排序的，所以复杂度是 $O((n+m)\log (n+m))$。

::::info[点此查看代码，注意本题数据范围会爆 `long long`]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int __int128
#define putchar putchar_unlocked
#define getchar getchar_unlocked
#define chkmax(x,y) (x)=max((x),(y))
const int N=400005;
priority_queue<int> q;
int n,m,f,ans,a[N],b[N],s[N],l[N],r[N],as[N];
bool cmp(int x,int y){return a[x]<a[y];}
int calc(int i){
    int res=l[i]+a[i]-as[i]*f;
    return res-(r[i]-a[i]+as[i]*f);
}
int read(){
    int x=0;char ch=getchar();
    while(!isdigit(ch))  ch=getchar();
    while(isdigit(ch))
        x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return x;
}
void write(int x){
    if(x<0)  return putchar('-'),write(-x);
    if(x>=10)  write(x/10);putchar(x%10+'0');
}
void solve(){
    while(!q.empty())  q.pop();
    n=read(),m=read(),f=read(),iota(b,b+n+m+1,0);
    fill(l,l+n+1,0),fill(r,r+n+1,0);
    for(int i=1;i<=n+m;i++)  a[i]=read();
    sort(a+1,a+n+1),sort(b+1,b+n+m+1,cmp);
    for(int i=1;i<=n+m;i++){
        s[i]=s[i-1]+(b[i]>n);
        if(b[i]<=n)  as[b[i]]=s[i];
        if(b[i]>n)  continue;
        for(int j=i-1;j>0;j--){
            int dis=(a[b[i]]-a[b[j]])*2;
            if(b[j]<=n){
                int tmp=(i-j-1)*f-dis;
                chkmax(l[b[i]],l[b[j]]+tmp);
                break;
            }
            chkmax(l[b[i]],(i-j)*f-dis);
        }
    }
    for(int i=n+m;i>0;i--){
        if(b[i]>n)  continue;
        for(int j=i+1;j<=n+m;j++){
            int dis=(a[b[j]]-a[b[i]])*2;
            if(b[j]<=n){
                int tmp=(j-i-1)*f-dis;
                chkmax(r[b[i]],r[b[j]]+tmp);
                break;
            }
            chkmax(r[b[i]],(j-i)*f-dis);
        }
    }
    ans=l[1]+a[1]-as[1]*f;
    for(int i=2;i<=n;i++)  ans+=r[i]-a[i]+as[i]*f;
    for(int i=2;i<n;i+=2){
        q.push(calc(i)),q.push(calc(i+1));
        ans+=q.top(),q.pop();
    }
    return write(ans),cout<<"\n",void();
}
signed main(){int t=read();while(t--)  solve();}
```
::::
