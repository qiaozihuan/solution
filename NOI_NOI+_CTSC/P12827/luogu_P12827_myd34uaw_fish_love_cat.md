大脑宕机了。忘记处理的是序列来着，写着写着理解成处理的是基里的数了。

非常好的线性基题啊，考察了选手对于线性基的理解，我忘光了于是只有 15pts 被炸飞了（大哭）。

---

先考虑暴力 50pts 做法：

非常自然的想到线性基。

偶数的限制容易想到把每个数字加上 $2^{30}$，对于操作零如果不取偶数个那么异或出来的值至少有 $2^{30}$，显然不可能被计算方案。

然后赛时想到这没想到操作一怎么处理。

显然只需要把 $x$ 也加上 $2^{30}$，直接正常线性基做就行，为了最大化肯定不能取奇数个数，否则答案肯定小于 $2^{30}$。

那么偶数的限制就没了，回到原问题。

操作一不用看了啊，线性基出来的答案减掉多出来的 $2^{30}$ 就是结果。

对于操作零，我们知道线性基是可以求异或出来某个数在所有能够异或出来的数的排名的，于是直接做完了。

我们假设总共有 $d$ 个值试图加入线性基但是没有实际插入。

观察线性基的定义，注意到这些值可以被基里的数抵消，因此它们的选取与否不会影响最终的异或结果，这启示我们对于每一个可能的异或值总共有 $2^d$ 种方案。

那么总的就是 $k\times 2^d$。

但是还有细节，由于可以不选择，所以还要加一。

另外的，如果说能异或出 $0$，那么只靠基里的数是不会有方案的，所以还要减一。

然后没了。

对于每个询问暴力插入能拿 50pts。

代码：

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
inline char get_char(bool op=1){
    if(op)return getchar();
    static char buf[1000000],*p1=buf,*p2=buf;
    return p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++;
}
int read(){
    int sum=0,fish=1;
    char c=get_char();
    while((c<'0'||c>'9')&&c!='-')c=get_char();
    if(c=='-')fish=-1,c=get_char();
    while(c>='0'&&c<='9')sum=sum*10+(c-'0'),c=get_char();
    return sum*fish;
}
void print(int x){
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else print(x/10),putchar(x%10+'0');
}
using namespace std;
#define ll long long
int qpow(ll a,ll b=mod-2){
    ll ans=1;
    while(b){
        if(b&1)ans=ans*a%mod;
        b>>=1;
        a=a*a%mod;
    }
    return ans;
}
const int MB=30;
int p[500005][MB+5],t[500005][MB+5];
void ins(int x,int op){
	for(int i=MB;i>=0;i--)
    p[op][i]=p[op-1][i],
    t[op][i]=t[op-1][i];
    int qwq=op;
	for(int i=MB;i>=0;i--)
	if((1ll<<i)&x){
		if(!p[op][i]){p[op][i]=x,t[op][i]=qwq;return;}
		if(qwq>t[op][i]){
            swap(x,p[op][i]);
            swap(qwq,t[op][i]);
        }
        x^=p[op][i];
	}
}
int askmax(int x,int l,int r){
	int ans=x;
	for(int i=MB;i>=0;i--)
    if(t[r][i]>=l&&(ans^p[r][i])>ans)
    ans^=p[r][i];
	return ans-(1<<30);
}
int askmin(int l,int r){
    int qwq=0;
    for(int i=0;i<=MB;i++)
    if(p[r][i]&&t[r][i]>=l)qwq++;
    if(qwq<r-l+1)return 0;
	for(int i=0;i<=MB;i++)
    if(t[r][i]>=l&&p[r][i])
    return p[r][i];
}
int pwp[MB+5];
int pdl[MB+5];
int sum;
void build(int x,int l){
    sum=0;
    for(int i=0;i<=MB;i++)
    pwp[i]=0;
    for(int i=0;i<=MB;i++)
    if(p[x][i]&&t[x][i]>=l){
        int qwq=p[x][i];
        for(int j=MB;j>=0;j--)
        if((1ll<<j)&qwq){
            if(!pwp[j]){
                pwp[j]=qwq;
                sum++;
                break;
            }
            qwq^=pwp[j];
        }
    }
    for(int i=MB;i>=0;i--)
    if(pwp[i])
    for(int j=i-1;j>=0;j--)
    if(pwp[i]&(1ll<<j)) 
    pwp[i]^=pwp[j];
    sum=0;
    for(int i=0;i<=MB;i++)
    if(pwp[i])pdl[sum++]=pwp[i];
    for(int i=0;i<sum;i++)
    pwp[i]=pdl[i];
}
int getrk(int x) {
    int qwq=0,ret=0;
    for(int i=sum-1;i>=0;i--)
    if((qwq^pwp[i])<=x){
        qwq^=pwp[i];
        ret|=(1ll<<i);
    }
    return ret;
}
int a[500005];
void solve(){
    int n=read(),q=read();
    for(int i=1;i<=n;i++)
    a[i]=read()+(1<<30),ins(a[i],i);
    while(q--){
        int op=read(),l=read(),r=read(),x=read();
        if(op)print(askmax(x+(1<<30),l,r)),puts("");
        else{
            build(r,l);
            ll flc=1,qwq=0;
            for(int i=0;i<=MB;i++) 
            if(p[r][i]&&t[r][i]>=l) 
            qwq++;
            flc=qpow(2,r-l+1-qwq);
            ll L=0;
            bool zero=sum<r-l+1;
            if(sum==0)L=x>=0;
            else L=getrk(x)+zero;
            print((L*flc+1-zero)%mod),puts("");
        }
    }
}
signed main(){
    int t=read();
    while(t--)solve();
    return 0;
}
//「为什么会说到这个啊我的意思是请不要把我和学姊相提并论，不对能和学姊相提并论这件事本身是一种光荣但这次是不太一样的，应该说我和费奥多尔没有那种关系我们非常讨厌彼此，不管就个人来说还是就任务来说那家伙都只是我的敌人而已。」

//「请你不要露出那种『哎呀真不坦率』的温柔笑容，看了很刺眼。」

//「哎呀，缇亚忒你还真是可爱呢。」

//「不是，就说了，不一样就是不一样啦！」
```

补一个赛时（口胡）思路：

询问不带修诶，考虑莫队。

但是传统线性基不能删除，于是使用回滚莫队。

期望复杂度 $O(q\sqrt n \log V)$，不过还是过不了吧，但应该是可以多打点分。

---

正解：

使用前缀线性基。

这样建立线性基的瓶颈就没了，于是能过。

~~不会啊，等我学了再来补 /fad~~

~~不过十有八九不会再学了，摆烂了。~~

Upd：来补了。学前缀线性基后突然想起来这个烂尾了。

时间复杂度 $O(n\log^2 n)$，上面的代码更换为 AC 代码。

其实就是对每个前缀建一个线性基，同时每一位额外维护一个时间标记，插入的时候贪心保留标记大的点。

查询的时候直接用右端点的线性基，时间戳如果比左端点低就忽略即可。

---

线性基太强大了。
