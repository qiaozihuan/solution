容易看出来的是，一个区间的最大矩形面积为区间长度乘以区间高度最小值。

思考如何求一个值 $x$ 的排名。首先先求出来每个点 $i$ 的以该点高度作为区间最小值的左边界 $l_i$ 和右边界 $r_i$，然后枚举每个点 $i$，求出来以这个点为区间最小值的总贡献小于当前值的总区间数。

那么总贡献小于当前值的总区间数怎么算呢？

这等同于：设 $len=\min(\lfloor \frac{x-1}{h_i} \rfloor,r_i-l_i+1)$，$f_i(x)=$ 以 $i$ 为最小值的区间中区间长度等于 $x$ 的区间数，求 $\sum_{j=1}^{len} f_i(j)$。

设 $S=\min(i-l_i+1,r_i-i+1)$，$T=\max(i-l_i+1,r_i-i+1)$，易得：

$$
f_i(x)=
\begin{cases}
x,&x\le S \\
S,&S<x\le T \\
S+T-x,&T<x\le r_i-l_i+1
\end{cases}
$$

直接计算即可。

接下来做法就很简单了。首先二分出 $L$ 位置的值 $x$ 和 $R$ 位置的值 $y$，然后将所有贡献 $\in (x,y)$ 的找出来（这是容易的），然后输出即可。

实现上会有点细节。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/pb_ds/trie_policy.hpp>
#include<ext/pb_ds/priority_queue.hpp>
namespace fast_IO {
#define FASTIO
#define IOSIZE 100000
    char ibuf[IOSIZE],obuf[IOSIZE];
    char *p1=ibuf,*p2=ibuf,*p3=obuf;
#define ONLINE_JUDGE 1
#ifdef ONLINE_JUDGE
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#endif//fread in OJ,stdio in local
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
    template<typename T>inline T read() {
        T s=0;
        int w=1;
        char ch;
        while(ch=getchar(),!isdigit(ch)and(ch !=EOF))
            if(ch=='-') w=-1;
        if(ch==EOF) return false;
        while(isdigit(ch)) s=s*10+ch-48,ch=getchar();
        return s*w;
    }
    template<typename T> inline bool read(T &s) {
        s=0;
        int w=1;
        char ch;
        while(ch=getchar(),!isdigit(ch) and(ch !=EOF)) if(ch=='-') w=-1;
        if(ch==EOF) return false;
        while(isdigit(ch))
            s=s*10+ch-48,ch=getchar();
        return s*=w,true;
    }
    inline bool read(char &s) {
        while(s=getchar(),isspace(s));
        return true;
    }
    inline bool read(char *s) {
        char ch;
        while(ch=getchar(),isspace(ch));
        if(ch==EOF)
            return false;
        while(!isspace(ch))
            *s++=ch,ch=getchar();
        *s='\000';
        return true;
    }
    template<typename T>inline void print(T x) {
        if(x<0) putchar('-'),x=-x;
        if(x>9) print(x / 10);
        putchar(x % 10+48);
    }
    inline void print(char x) {
        putchar(x);
    }
    inline void print(char *x) {
        while(*x) putchar(*x++);
    }
    inline void print(const char *x) {
        for(int i=0; x[i]; i++) putchar(x[i]);
    }
#ifdef _GLIBCXX_STRING
    inline bool read(std::string& s) {
        s="";
        char ch;
        while(ch=getchar(),isspace(ch));
        if(ch==EOF) return false;
        while(!isspace(ch)) s+=ch,ch=getchar();
        return true;
    }
    inline void print(std::string x) {
        for(int i=0,n=x.size(); i<n; i++)
            putchar(x[i]);
    }
#endif//string
    template<typename T,typename... T1>inline int read(T& a,T1&... other) {
        return read(a)+read(other...);
    }
    template<typename T,typename... T1>inline void print(T a,T1... other) {
        print(a);
        print(other...);
    }
    struct Fast_IO {
        ~Fast_IO() {
            fwrite(obuf,p3-obuf,1,stdout);
        }
    } io;
    template<typename T>Fast_IO&operator>>(Fast_IO &io,T &b) {
        return read(b),io;
    }
    template<typename T>Fast_IO&operator<<(Fast_IO &io,T b) {
        return print(b),io;
    }
#define cout io
#define cin io
#define endl '\n'
}
using namespace fast_IO;
using namespace std;
//using namespace __gnu_cxx;
//using namespace __gnu_pbds;
#define int long long
#define double long double
#define pii pair<int,int>
#define kor(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define qor(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define ror(i,a,b,c) for(int i=(a);i<=(b);i=(c))
#define nor(i,a,b,c) for(int i=(a);i>=(b);i=(c))
const int N=3e5+5;
int n,a[N],L[N],R[N],S,T;
priority_queue<int,vector<int>,greater<int> > q;
stack<int> st;
int rankqwq(int x){
    int rk=1;
    kor(i,1,n,1){
        int fuc=min((x-1)/a[i],R[i]-L[i]+1);
        int dic=min(i-L[i]+1,R[i]-i+1);
        int mac=max(i-L[i]+1,R[i]-i+1);
        if(fuc<=0) continue;
        fuc=min(fuc,dic+mac-1);
        if(fuc<=dic) rk+=(fuc+1)*fuc/2;
        else if(fuc<=mac) rk+=(dic+1)*dic/2+dic*(fuc-dic);
        else rk+=(dic+1)*dic/2+dic*(mac-dic)+(2*dic+mac-1-fuc)*(fuc-mac)/2;
    }
    return rk;
}
int getrkqwq(int rk){
    int l=1,r=3e14,mid,ans;
    while(l<=r){
        mid=(l+r>>1);
        if(rankqwq(mid)<=rk){
            l=mid+1;
            ans=mid;
        }else r=mid-1;
    }
    return ans;
}
signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    cin>>n;
    kor(i,1,n,1) cin>>a[i];
    cin>>S>>T;
    kor(i,1,n,1){
        while(st.size()&&a[st.top()]>=a[i]) st.pop();
        if(st.size()) L[i]=st.top()+1;
        else L[i]=1;
        st.push(i);
    }
    while(st.size()) st.pop();
    qor(i,n,1,1){
        while(st.size()&&a[st.top()]>a[i]) st.pop();
        if(st.size()) R[i]=st.top()-1;
        else R[i]=n;
        st.push(i);
    }
    int sL=getrkqwq(S);
    int sR=getrkqwq(T);
    if(sL==sR){
        kor(i,1,T-S+1,1)
            cout<<sL<<' ';
        return 0;
    }
    int Ls=min(rankqwq(sL+1)-S,T-S+1);
    int Rs=min(T-rankqwq(sR)+1,T-S+1);
    kor(i,1,n,1){
        int ttk=sL/a[i]+1;
        int fck=min((sR-1)/a[i],R[i]-L[i]+1);
        int dic=min(i-L[i]+1,R[i]-i+1);
        int mac=max(i-L[i]+1,R[i]-i+1);
        kor(j,ttk,fck,1){
            int cnt=0;
            if(j<=dic) cnt=j;
            else if(j<=mac) cnt=dic;
            else cnt=dic+mac-j;
            while(cnt--) q.push(j*a[i]);
        }
    }
    kor(i,1,Ls,1) cout<<sL<<' ';
    while(q.size()) cout<<q.top()<<' ',q.pop();
    kor(i,1,Rs,1) cout<<sR<<' ';
    return 0;
}
```

:::
