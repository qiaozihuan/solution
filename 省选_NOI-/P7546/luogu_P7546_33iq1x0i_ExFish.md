随机跳到的抽象题目，但是感觉较为水。一个位置的权值是其下标的约数个数。一个子串的权值是其下标之和。一个合法子串应当可以分成 $\ge S$ 个长度为 $l\le len\le r$ 的段，且任意两段相同位置的不同字符相同。注意 $r-l\le 10$。

我们知道了这一点所以我们可以考虑枚举 $len$。对于每一个字母和每一种长度都要维护一下可以往右多少个段，因为值域只有大小写字母所以不会超过 $52$，可以直接做。但是我们仍然需要一点点小优化，也就是单调队列维护最小值，来求得固定长度可以使得最大打磨值的情况。

具体看代码注释。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=5e5+10;
int n,l,r,S,ys[N],rch[15][N];
int q[N],qf,qr;
ll sys[N];
string s;
bool ch[256];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>l>>r>>S>>s;
    s=" "+s;
    for(int i=1;i<=n;i++) // 计算约数个数
        for(int j=i;j<=n;j+=i)
            ys[j]++;
    for(int i=1;i<=n;i++)
        sys[i]=sys[i-1]+ys[i]; // 预处理约数个数前缀和
    for(int len=l;len<=r;len++){
        for(int i=1;i<=n;i++){
            int j,cnt;
            for(j=i,cnt=0;j<=n&&!ch[s[j]];j+=len,cnt++)
                ch[s[j]]=1;
            rch[len-l][i]+=cnt; // 预处理位置最多延伸多少
            for(int k=i;k<j;k+=len)
                ch[s[k]]=0; // 注意不能直接清空，把修改过了的清空即可
        }
    }
    ll ans=-1;
    for(int len=l;len<=r;len++){ // 枚举区间长度求解
        qf=0,qr=-1;
        for(int i=1;i<len;i++){ 
            while(qf<=qr&&i-q[qf]>=len)
                qf++;
            while(qf<=qr&&rch[len-l][q[qr]]>=rch[len-l][i]) // 当一个点比队尾位置可以延伸更远，那么我们考虑踢掉队尾
                qr--;
            q[++qr]=i; // 记录区间右端点
        }
        for(int i=1;i<=n-len+1;i++){ // 计算答案
            while(qf<=qr&&i>=1+q[qf])
                qf++; // 当 当前区间左端点 比队内更大，说明超过了一个 len 的单位长度，会重复入队，需要剔除
            while(qf<=qr&&rch[len-l][q[qr]]>=rch[len-l][i+len-1])
                qr--; // 同理也可以延伸时踢掉队尾
            q[++qr]=i+len-1;
            // 考虑选择区间 [i,i+len-1] 作为合法区间
            if(rch[len-l][q[qf]]<S)
                continue; // 选的不够 S 段，该罚
            ans=max(ans,sys[i+rch[len-l][q[qf]]*len-1]-sys[i-1]); // 位置上提供的贡献，也就是队头区间之头延伸多次之后减去 i，即可获得区间的贡献
        }
    }
    cout<<ans;
    return 0;
}
```
