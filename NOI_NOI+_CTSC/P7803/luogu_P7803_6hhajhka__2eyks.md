题目相当于有一个通过对 $s_a,s_b,s_c$ 进行操作得到的字符串集合 $S$，你需要维护字符串 $t$ 上的区间推平操作，每次操作后查询 $t\in S$ 是否成立。

如果能快速求出 $S$ 的具体内容，或者得出 $t\in S$ 时 $t$ 满足的性质，就很容易解题了。

突破口肯定在这个 $\operatorname{cross}$ 操作上。由于 $\operatorname{cross}$ 操作是对字符串每一位单独考虑的，故考虑这个操作对单个字符有什么性质。

按照套路，将 $\text{JOI}$ 这三个字符分别替换为三个整数，而对于字符运算操作，可以用整数值总和对 $3$ 取模的方式规约。

这里 $\text{JOI}$ 分别取 $1,2,0$，在字符运算时，假设两个字符的对应整数值为 $x,y$，得到的新字符的整数值则为 $(2x+2y)\bmod3$。可惜这个性质仍不足以解题。

继续找性质，发现对于任意字符 $x,y\in\{\text{J},\text{O},\text{I}\}$，都满足 $(x\operatorname{cross}y)\operatorname{cross}x=x\operatorname{cross}(y\operatorname{cross}x)=y$。可以通过上一个性质得到。

也就是说，一个字符串不会在运算中出现超过两次，否则一定有重复。

这样，可以证明 $|S|\leq9$，且可以求出具体内容：

- $s_a$；
- $s_b$；
- $s_c$；
- $s_a\operatorname{cross}s_b$；
- $s_a\operatorname{cross}s_c$；
- $s_b\operatorname{cross}s_c$；
- $(s_a\operatorname{cross}s_b)\operatorname{cross}s_c$；
- $(s_a\operatorname{cross}s_c)\operatorname{cross}s_b$；
- $(s_b\operatorname{cross}s_c)\operatorname{cross}s_a$。

直接改存这九种可能字符串的哈希值，再动态维护一下 $t$ 的哈希值就做完了。~~别偷懒写自然溢出单哈希~~。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=2e5+5,Base=233,M=1949100103;
const char ch[]={'I','J','O'};
int n,Q,p[N],pre[N];
string a,b,c,s;
set<int>hsh;
int getval(char x){
    if (x=='J')
        return 1;
    if (x=='O')
        return 2;
    return 0;
}
string cross(string x,string y){
    string rt=" ";
    fo(i,1,n)
        rt+=ch[(2*getval(x[i])+2*getval(y[i]))%3];
    return rt;
}
int gethash(string x){
    int hsh=0;
    fo(i,1,n)
        (hsh+=getval(x[i])*p[i]%M)%=M;
    return hsh;
}
namespace SGT{
    #define lc (x<<1)
    #define rc (x<<1|1)
    #define mid ((l+r)>>1)
    int sum[N<<2],tag[N<<2];
    void build(int x,int l,int r){
        tag[x]=-1;
        if (l==r){
            sum[x]=getval(s[l])*Base%M;
            return;
        }
        build(lc,l,mid);
        build(rc,mid+1,r);
        sum[x]=(sum[lc]+sum[rc]*p[mid-l+1]%M)%M;
    }
    void modify(int x,int l,int r,int ql,int qr,int k){
        if (ql<=l&&r<=qr){
            tag[x]=k;
            sum[x]=pre[r-l+1]*k%M;
            return;
        }
        if (tag[x]!=-1){
            tag[lc]=tag[rc]=tag[x];
            sum[lc]=pre[mid-l+1]*tag[x]%M;
            sum[rc]=pre[r-mid]*tag[x]%M;
            tag[x]=-1;
        }
        if (ql<=mid)
            modify(lc,l,mid,ql,qr,k);
        if (qr>mid)
            modify(rc,mid+1,r,ql,qr,k);
        sum[x]=(sum[lc]+sum[rc]*p[mid-l+1]%M)%M;
    }
}
using namespace SGT;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>a>>b>>c;
    a=' '+a,b=' '+b,c=' '+c;
    p[0]=1;
    fo(i,1,n){
        p[i]=p[i-1]*Base%M;
        pre[i]=(pre[i-1]+p[i])%M;
    }
    hsh.insert(gethash(a));
    hsh.insert(gethash(b));
    hsh.insert(gethash(c));
    hsh.insert(gethash(cross(a,b)));
    hsh.insert(gethash(cross(a,c)));
    hsh.insert(gethash(cross(b,c)));
    hsh.insert(gethash(cross(cross(a,b),c)));
    hsh.insert(gethash(cross(cross(a,c),b)));
    hsh.insert(gethash(cross(cross(b,c),a)));
    cin>>Q>>s,s=' '+s;
    build(1,1,n);
    if (hsh.find(sum[1])!=hsh.end())
        cout<<"Yes\n";
    else cout<<"No\n";
    while (Q--){
        int l,r;
        char ch;
        cin>>l>>r>>ch;
        modify(1,1,n,l,r,getval(ch));
        if (hsh.find(sum[1])!=hsh.end())
            cout<<"Yes\n";
        else cout<<"No\n";
    }
    return 0;
}
```
