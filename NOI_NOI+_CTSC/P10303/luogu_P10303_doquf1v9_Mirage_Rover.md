我们充分发扬人类智慧，使用模拟退火 + 爬山来通过此题。

### 叠甲

爬山与模拟退火都是启发式算法，不能保证严格全局最优，本题解仅供参考。

## 题意

给你 $n$ 个三元组 $(a_i,b_i,c_i)$ 和一个初始状态 $s$，每次选择一个三元组 $i$，使 $s$ 变为 $a_i|s|+b_is+c_i$，你需要决定一个遍历顺序，使得最终的 $s$ 最大，输出这个值。

## 思路

第一眼：这不唐题吗？考虑随机扰动遍历顺序即可。

注意到答案很大，我们用 `__int128_t` 来存，然而中间状态也可能很大，直接拿原始值算退火概率不太合适，于是我们套一层带符号的对数变换，压一下数值范围。

然后你会卡在 $55$ 分无能狂怒。

所以我们需要考虑优化。

每次退火结束后，我们再跑一遍爬山。每轮枚举所有位置对，看看交换哪两个位置能让答案变得最大。

然后你就卡过去了。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define int128 __int128_t
using namespace std;
const int N=20;
int n,s;
int128 ans;
int a[N],b[N],c[N],ord[N],best[N];
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
int128 iabs(int128 x){
    return x<0?-x:x;
}
int128 calc(){ // 估价函数
    int128 res=s;
    for(int i=1;i<=n;i++){
        int id=ord[i];
        res=(int128)a[id]*iabs(res)+b[id]*res+c[id];
    }
    return res;
}
long double score(int128 x){ // 压缩目标函数
    long double v=(long double)x;
    if(x>=0) return log1pl(v);
    return -log1pl(-v);
}
void improve(){ // 爬山更新局部最优解
    while(1){
        int128 mx=calc();
        int bx=0,by=0;
        for(int i=1;i<=n;i++){ // 枚举所有数两两交换
            for(int j=i+1;j<=n;j++){
                swap(ord[i],ord[j]);
                int128 v=calc();
                if(v>mx){
                    mx=v;
                    bx=i;
                    by=j;
                }
                swap(ord[i],ord[j]);
            }
        }
        if(!bx) break;
        swap(ord[bx],ord[by]);
        if(mx>ans){
            ans=mx;
            for(int i=1;i<=n;i++) best[i]=ord[i]; // 更新最优解
        }
    }
}
void SA(){
    long double T=0.2l,dT=0.995l;
    if(rng()%3){ // 选择初始解
        for(int i=1;i<=n;i++) ord[i]=best[i]; // 继承当前最优解
        if(rng()%2){
            for(int k=0;k<3;k++){ // 对当前最优解进行随机扰动
                int x=rng()%n+1,y=rng()%n+1;
                swap(ord[x],ord[y]);
            }
        }
    }
    else shuffle(ord+1,ord+n+1,rng); // 随机全新序列
    int128 cur=calc();
    long double scur=score(cur);
    while(T>1e-5l){
        int nx=rng()%n+1,ny=rng()%n+1;
        if(nx==ny){
            T*=dT;
            continue;
        }
        swap(ord[nx],ord[ny]);
        int128 nv=calc();
        long double snv=score(nv),dE=scur-snv;
        if(dE<0||exp(-dE/T)>(long double)rng()/(long double)rng.max()){
            cur=nv;
            scur=snv;
            if(cur>ans){
                ans=cur;
                for(int i=1;i<=n;i++) best[i]=ord[i];
            }
        }
        else swap(ord[nx],ord[ny]);
        T*=dT;
    }
    improve(); // 每次跑完退火就跑一遍爬山
}
void print128(int128 x){
    if(x<0){
        cout<<'-';
        x=-x;
    }
    if(x>=10) print128(x/10);
    cout<<char('0'+x%10);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>s;
    for(int i=1;i<=n;i++){
        cin>>a[i]>>b[i]>>c[i];
        ord[i]=i;
    }
    shuffle(ord+1,ord+n+1,rng);
    for(int i=1;i<=n;i++) best[i]=ord[i];
    ans=calc();
    while((double)clock()/CLOCKS_PER_SEC<=0.90) SA();
    print128(ans);
    return 0;
}
```
