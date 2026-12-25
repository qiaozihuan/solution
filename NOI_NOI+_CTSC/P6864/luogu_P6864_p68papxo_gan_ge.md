一个抽象的做法。

一些性质：  
1. 我们任意时刻得到的括号序列必然形如 $((\dots)\dots)\dots$，且 $\dots$ 必为 $()()()\dots$；即不会出现形如 $(\dots)(\dots)(\dots)$ 的括号序列；
2. 对于一段形如 $(({\color{orange} \dots}) {\color{red} \dots})\dots$ 的序列，对于红色这段的括号，它不会对黄色或黑色两段产生贡献，若红色这段有 $n$ 个 $()$，则其贡献为 $(n+1)\times(n+2)\div2$。

由这两个性质可知，我们只需要维护每两个后括号之间有多少个 $()$，直接给每个上述区间标号开桶。

此时我们就有了数个带权的点。

但由于有撤销，会让我们出现合并和分离操作，使得之前的点形成数个不交的区间，发现与珂朵莉树的维护极为相似，所以我们用 `set` 维护每个区间，朴素地进行修改即可。

这时由于区间已被合并，我们要用区间的总和统计贡献，可以采用树状数组或线段树。

对于每个操作就如下处理：  
+ 操作一：给当前最后一个桶 $+1$；
+ 操作二：建一个新桶；
+ 撤销操作一：给相应的桶 $-1$；
+ 撤销操作二：合并两桶;
+ 撤销对操作一的撤销：给相应的桶 $+1$；
+ 撤销对操作二的撤销：分裂两桶。

修改时把原贡献减去，再加上新贡献即可得到答案。

复杂度 $O(n\log(n))$，可以通过本题。

注意：慎重使用 `set<pair<int,int> >` 极容易找错区间。

附代码：
```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef long double ld;

const int N=2e5+10;

namespace tools{
    class BIT{
        private: int tr[N],len;
        public:
            inline int lowbit(const int &x){return x&-x;}
            inline void init(const int &x){ len=x;}
            inline void add(int x,int val){
                for(;x<=len;x+=lowbit(x)) tr[x]+=val;
            }
            inline int query(int x){
                int res=0;
                for(;x;x-=lowbit(x)) res+=tr[x];
                return res;
            }
    };
}

tools::BIT bit;

struct change{
    int opt,x,y;    //opt=1:x处+-,opt=2:分裂x,y,opt=3:合并x,y
}p[N];

struct node{
    int l,r;
    bool operator < (const node &t) const{
        return r<t.r;
    }
};


int n,now=1;

ll ans=1;

set<node> st;

int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n; bit.init(n);
    st.insert({now,now});
    for(int i=1,opt,x;i<=n;i++){
        cin>>opt;
        if(opt==1){
            auto it=st.rbegin();
            int l=(*it).l,r=(*it).r;
            int sum=bit.query(r)-bit.query(l-1);
            ans-=1ll*(sum+1)*(sum+2)/2;
            sum++;
            bit.add(now,1);
            p[i]={1,now,1};
            ans+=1ll*(sum+1)*(sum+2)/2;
        }
        else if(opt==2){
            now++,ans++;
            st.insert({now,now});
            p[i]={2,now-1,now};
        }
        else{
            cin>>x;
            change nd=p[x];
            if(nd.opt==1){
                auto it=st.lower_bound({nd.x,nd.x});
                int l=(*it).l,r=(*it).r;
                int sum=bit.query(r)-bit.query(l-1);
                ans-=1ll*(sum+1)*(sum+2)/2;
                sum-=nd.y;
                bit.add(nd.x,-nd.y);
                p[i]={1,nd.x,-nd.y};
                ans+=1ll*(sum+1)*(sum+2)/2;
            }
            else if(nd.opt==2){
                auto itl=st.lower_bound({nd.x,nd.x}),itr=st.lower_bound({nd.y,nd.y});
                int ll=(*itl).l,lr=(*itl).r;
                int rl=(*itr).l,rr=(*itr).r;
                int suml=bit.query(lr)-bit.query(ll-1),sumr=bit.query(rr)-bit.query(rl-1);
                ans-=1ll*(suml+1)*(suml+2)/2,ans-=1ll*(sumr+1)*(sumr+2)/2;
                st.erase(itl),st.erase(itr);
                st.insert({ll,rr});
                ans+=1ll*(suml+sumr+1)*(suml+sumr+2)/2;
                p[i]={3,nd.x,nd.y};
            }
            else{
                auto it=st.lower_bound({nd.x,nd.x});
                int l=(*it).l,r=(*it).r;
                int sum=bit.query(r)-bit.query(l-1);
                ans-=1ll*(sum+1)*(sum+2)/2;
                st.erase(it);
                st.insert({l,nd.x}),st.insert({nd.y,r});
                int suml=bit.query(nd.x)-bit.query(l-1),sumr=bit.query(r)-bit.query(nd.y-1);
                ans+=1ll*(suml+1)*(suml+2)/2,ans+=1ll*(sumr+1)*(sumr+2)/2;
                p[i]={2,nd.x,nd.y};
            }
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
