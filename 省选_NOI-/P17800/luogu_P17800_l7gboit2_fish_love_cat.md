乱搞做法力量巨大！/hec  
~~不过因为是乱搞所以欢迎来叉。~~

---

事实上就是，你发现可以构造一个 Y 字形，然后分叉的两条异或和相同，假设都是 $b$，然后主干部分的异或和是 $c$，令 $b\oplus c=x$ 就可以了。

这个 $c$ 容易发现其实就是 $[1,n]$ 所有数的异或和，因为 $c\oplus b\oplus b=c$，于是 $b$ 其实也是已知的。

那你考虑去构造两个 $b$。哦其实在这之前需要先判断一轮 $x$ 能不能被异或出来，~~于是考虑把所有数字插进线性基~~哦不用那么麻烦因为这个线性基一定是关于较低的几位满秩的，所以可以直接算出能够异或的最大值然后比较一下就可以了。

然后 $x$ 能被异或出来 $b$ 就没道理不能，考虑先构造一个 $b$。

抽出 $[1,n]$ 中所有的 $2$ 的幂次，然后选出一批异或出 $b$，这个作为方案一。在 $[1,n]$ 中随意选两个数 $p$ 和 $q$ 使得 $p\oplus q=b$，这个作为方案二。显然两个方案都存在（至少）一种构造。

把选中的构造的数字先拉出来，然后接着剩下的数字插进线性基，接着求一个 $b$ 的构造即可，无解就说明这个方案倒闭了。

只要选中一个 $b$ 的构造后，再用线性基跑一组 $b$ 的构造，那么剩下的元素自然就组成了一条异或和是 $c$ 的链（要特判空集），直接构造树就可以了。

只做方案一，如果无解直接输出 `No`，有 96pts。如果方案一无解，用方案二再构造一遍，还是无解就输出 `No`，可以获得 100pts。

能卡吗，我不知道 /hec

时间复杂度是 $O(n\log n)$ 的，注意用 `bitset` 维护构造方案的时候要剪枝，如果插入失败的话就不要维护方案了，否则会退化成 $O(\frac{n^2\log n}w)$ 的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define f(x) (x&2?x&1?x:1:x&1?1^x:0)
bitset<100005>B[20];
int t[20];
bitset<100005>flc2;
void ins(int x,int id){
    bool use=0;
    int qwq=x;
    for(int i=19;i>=0;i--)
    if((1<<i)&qwq){
        if(!t[i])use=1;
        qwq^=t[i];
    }
    if(!use)return;
    flc2.reset();
    flc2[id]=1;
    for(int i=19;i>=0;i--)
    if((1<<i)&x){
        if(!t[i]){
            t[i]=x;
            B[i]=flc2;
            return;
        }
        flc2^=B[i];
        x^=t[i];
    }
}
bitset<100005>flc;
bool qry(int x){
    flc.reset();
    for(int i=19;i>=0;i--)
    if((1<<i)&x){
        if(t[i]==0)return 0;
        flc^=B[i],x^=t[i];
    }
    return 1;
}
bool flg[100005];
int ans[100005];
bool sol2(int n,int x){
    memset(t,0,sizeof t);
    for(int i=0;i<20;i++)B[i].reset();
    memset(flg,0,sizeof flg);
    memset(ans,0,sizeof ans);
    bool meow=0;
    int A=-1,B=-1;
    for(int i=1;i<=n;i++){
        if((i&x)==i&&(i^x)<=n&&!meow){
            flg[i]=1;
            flg[i^x]=1;
            meow=1;
            A=i,B=i^x;
            continue;
        }
        if(i==B)continue;
        ins(i,i);
    }
    if(A==-1)return 0;
    if(!qry(x))return 0;
    for(int i=1;i<=n;i++)
    if(flc[i])flg[i]=1;
    int lst=0;
    for(int i=1;i<=n;i++)
    if(!flg[i])ans[i]=lst,lst=i;
    if(lst==0)return 0;
    cout<<"Yes\n";
    int lstt=lst;
    for(int i=1;i<=n;i++)
    if(flc[i]){ans[i]=lst,lst=i;}
    lst=lstt;
    for(int i=1;i<=n;i++)
    if(i==A||i==B)ans[i]=lst,lst=i;
    for(int i=1;i<=n;i++)cout<<ans[i]<<' ';
    cout<<'\n';
    return 1;
}
void solve(){
    memset(t,0,sizeof t);
    for(int i=0;i<20;i++)B[i].reset();
    memset(flg,0,sizeof flg);
    memset(ans,0,sizeof ans);
    int n,x;
    cin>>n>>x;
    int qwq=n,flcc=1;
    qwq>>=1;
    while(qwq)qwq>>=1,flcc=flcc<<1|1;
    if(x>flcc){
        cout<<"No\n";
        return;
    }
    n++;
    x^=f(n);n--;
    if(x==0){
        cout<<"Yes\n";
        for(int i=1;i<=n;i++)
        cout<<i-1<<' ';
        cout<<'\n';
        return;
    }
    for(int i=1;i<=n;i++){
        if(__builtin_popcount(i)==1&&(i&x)){
            flg[i]=1;
            continue;
        }
        ins(i,i);
    }
    if(!qry(x)){
        if(!sol2(n,x))cout<<"No\n";
        return;
    }
    for(int i=1;i<=n;i++)
    if(flc[i])flg[i]=1;
    int lst=0;
    for(int i=1;i<=n;i++)
    if(!flg[i])ans[i]=lst,lst=i;
    if(lst==0){
        cout<<"No\n";
        return;
    }
    cout<<"Yes\n";
    int lstt=lst;
    for(int i=1;i<=n;i++)
    if(flc[i]){ans[i]=lst,lst=i;}
    lst=lstt;
    for(int i=1;i<=n;i++)
    if(__builtin_popcount(i)==1&&(i&x))ans[i]=lst,lst=i;
    for(int i=1;i<=n;i++)cout<<ans[i]<<' ';
    cout<<'\n';
}
signed main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// 生きるたびにときどき どきどきする
// 月一はどきどきする
// 毎日どきどきする
//（上下斜めに）
```
