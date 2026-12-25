题目要求字典序最大，很容易想到从 `z` 到 `a` （从大到小）的将字母填在开头，只有这样字典序才会更大。

然后我们考虑实现，维护一个下标指针 $nw$，表示我们处理到哪里，很显然以 $nw$ 开头的当前字符 $c$ 的连续段是可以免费接上的，所以直接接上让长度更长。

然后找到当前字符 $c$ 的所有连续段，每一个连续段 $[l,r]$ 我们可以用一次删除将 $[nw+1,l-1]$ 这一部分删掉来接上这个连续段，因此要是连续段的段数 $ds \le k$，我们就可以用 $ds$ 次删除来拼上这些段，然后就是 $k-ds \to k$ 和用最后一段的右端点 $r$ 来 $r+1 \to nw$。

接下来我们考虑 $ds > k$ 的情况，我们需要从里面选出最大长度的 $k$ 段并且最后一段之后的后缀字典序尽可能大，最大长度很好满足，我们排序之后将前 $k$ 大的长度加起来就行了，现在问题是如何在保证长度最长的情况下使得后缀字典序最大。

我们考虑使用反悔贪心来保证前面的段数 $\le k-1$ 而且长度最大，要是加上当前段的长度等于排序后前 $k$ 大长度和，那这就是一种符合长度最大的一组构造，这时候比较后缀的字典序即可，哈希或者后缀数组都能轻松判断，然后这道题就做完了。

时间复杂度不好描述，但是严格小于 $O(Vn+n\log n)$，其中 $V=26$。（要是你像我一样写的二分哈希是 $O(Vn+n\log^2 n)$）。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define ll long long
#define FOR(i,a,b) for(int i=(a);i<=(int)b;i++)
#define ROF(i,a,b) for(int i=(b);i>=(int)a;i--)
const int N=1e5+10;
const ull B=1331;
using Vl=vector<int>;
using PI=array<ll,2>;
ull hs[N],_[N];int k,len;
string s;
inline ull gt(int st,int l){return hs[st+l-1]-_[l]*hs[st-1];}
inline bool ck(int a,int b){
    int l1=len-max(a,b)+1;
    int L=1,R=l1,mid,res=0;
    while(L<=R){
        mid=L+R>>1;
        if(gt(a,mid)==gt(b,mid)) L=mid+1,res=mid;
        else R=mid-1; 
    }//二分求最大的公共前缀
    return res==l1?a>b:s[a+res]<s[b+res];//相同比大小，不同比下一个字符就行了
}//判读从a,b开始的后缀那个字典序大
int main(){
//  freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    _[0]=1;
    FOR(i,1,N-10) _[i]=_[i-1]*B;
    int T;cin>>T;
    while(T--){
        cin>>k>>s;len=s.size();s=' '+s;
        int nw=1;string ans;
        FOR(i,1,len) hs[i]=hs[i-1]*B+s[i]-'a';
        for(char c='z';c>='a';c--){//从大到小贪心
            while(nw<=len&&s[nw]==c) ans+=s[nw++];//免费的连续的c
            if(nw>len) break;
            vector<PI> v;
            FOR(i,nw,len) if(s[i]==c){
                int j=i;
                while(j<len&&s[j+1]==c) j++;
                v.push_back({i,j});i=j+1; 
            }//找到所有c的连续段
            if(v.empty()) continue;
            if(v.size()<=k){//全选了
                for(auto [l,r]:v) for(;l<=r;l++) ans+=c;
                k-=v.size();nw=v.back()[1]+1;
                if(!k){ans+=s.substr(nw);break;}
                continue;
            }
            int mxlen=0;
            Vl v1;
            for(auto [l,r]:v) v1.push_back(r-l+1);
            sort(v1.begin(),v1.end(),greater<int>());v1.resize(k);
            for(int l:v1) mxlen+=l;//保留前k大的长度
            priority_queue<int> q;
            int pos=-1,res=0;
            for(auto [l,r]:v){
                if(res+r-l+1==mxlen) if(pos==-1||ck(pos,r)) pos=r;
                res+=r-l+1;q.push(-(r-l+1));
                if(q.size()==k) res+=q.top(),q.pop();//反悔
            }//找到后面字典序最大的一组构造
            FOR(i,1,mxlen) ans+=c;
            ans+=s.substr(pos+1);break;
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```

::::
