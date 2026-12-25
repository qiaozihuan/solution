这题首先看到之后感觉不好直接算，先直接分治一下。

考虑分治后计算经过中点的答案，首先一定有一边短一点。

考虑是这样的：

![](https://cdn.luogu.com.cn/upload/image_hosting/zbxsn1uc.png)

然后你考虑这样子也不好做，但是如果你从中间开始拼接就是：

![](https://cdn.luogu.com.cn/upload/image_hosting/gsbrfpxt.png)

这样比较好做，就是计算前缀和后缀的 Z 函数然后枚举长度判断一下就可以了。

这样每次复杂度就是 $O(qn\log n)$ 的，10 秒时限随便过。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 1000010
int n,q,z[N],z2[N],ans,pl;
string S,s,t;
void Z(int n,string s,int z[]){
    rep(i,1,n){z[i]=0;}
    z[1]=n;
    for(int i=2,l=0,r=0;i<=n;i++){
        if(i<=r){z[i]=min(z[i-l+1],r-i+1);}
        while(i+z[i]<=n&&s[i+z[i]]==s[z[i]+1]){z[i]++;}
        if(i+z[i]-1>r){l=i;r=i+z[i]-1;}
    }
}
void calc(int l,int r){
    if(l==r){return;}
    int mid=(l+r)>>1,lim=min(r-mid,mid-l+1);
    s=' ';t=' ';
    rep(i,mid+1,r){s+=S[i];}rep(i,l,mid){s+=S[i];}
    per(i,mid,l){t+=S[i];}per(i,r,mid+1){t+=S[i];}
    Z(r-l+1,s,z);Z(r-l+1,t,z2);
    rep(i,1,lim){
        int len1=min(z[i+1],(r-mid)-i),len2=z2[(mid-l+1)+(r-(i+mid)+1)];
        if(len1+len2>=i){
            if(i>ans){ans=i;pl=mid-len2+1;}
            else{if(i==ans){pl=min(pl,mid-len2+1);}}
        }
    }
    rep(i,1,lim){
        int len1=min(z2[i+1],(mid-l+1)-i),len2=z[(r-l+1)-i+1];
        if(len1+len2>=i){
            if(i>ans){ans=i;pl=mid-i-len1+1;}
            else{if(i==ans){pl=min(pl,mid-i-len1+1);}}
        }
    }
    calc(l,mid);calc(mid+1,r);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>q;
    cin>>s;s=' '+s;S=s;
    while(q--){
        int l,r;cin>>l>>r;
        ans=0;pl=l;
        calc(l,r);
        cout<<ans<<' '<<pl<<'\n';
    }
    return 0;
}
```
