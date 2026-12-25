先考虑一些简单情况。

当有权值为 $0$ 的时候，显然一个环会被变成若干多条链。先考虑链的情况。

1. 若棋子放在链头，则方向是唯一的。每走一步，我都一定会把上一条边删掉，否则下一手走回去并断边，就无路可走了。因此长度为奇数时先手必胜，否则后手必胜。
2. 当棋子放在中间时，考虑如下几种情况：

   - 当有一侧的长度为奇数时，往那边走并断一条边会走到必败态，因此先手必胜；
   - 当两侧均为偶数时，无论是否断边都会走到前面提到的必胜态，因此先手必败。
  
接下来考虑没有 $0$ 的情况。

1. 若环长为奇数，则先手可以断边变成偶链。因此先手必胜；

2. 若环长为偶数，则断边必败。考虑若先手将边权变为了 $1$，则下一个人的方向确定，走一圈之后先手会来到左右两侧均为 $1$ 的状态，必败，故把边权变为 $1$ 必败。以此类推，把边权变为最小值 $-1$ 必败，因此最小值的边不能走，断所有最小值边成链即可判断。

接下来考虑计数。有单点修改、区间查询，考虑线段树。每次判断首先求得区间最小值，判断是否是 $0$，若不是 $0$，则先判掉奇环，剩下的就都是将最小值处断开看链长，每一个长度为奇数的链，都会贡献长度 $+1$ 的答案；否则会贡献长度除以 $2$ 的答案。

在每个节点处维护区间最小值、左侧极长链长度、右侧极长链长度、该区间的总答案以及区间长度即可。合并节点时先判断两侧最小值是否相同，不同则直接将大的一侧合并到小的一侧的端链上；否则合并两个端链。合并时答案先减去原值，再加上新值即可。最后的答案要合成环，对左右端链进行类似的合并操作即可。复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
using namespace std;
typedef long long ll;
const int N=3e5+5,M=6,S=(1<<15)+5,inf=1e9+7,mo=1e9+7;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,q,a[N];
int getans(int x){
    if(x&1)return x+1;
    else return x/2;
}
struct node{
    int len,ll,lr,ans,minv;
    friend node operator+(node x,node y){
        node res;
        if(x.minv<y.minv){
            res.ans=x.ans-getans(x.lr)+getans(y.len+x.lr);
            res.len=x.len+y.len;
            res.ll=x.ll,res.lr=y.len+x.lr;
            res.minv=x.minv;
        }
        else if(x.minv>y.minv){
            res.ans=y.ans-getans(y.ll)+getans(x.len+y.ll);
            res.len=x.len+y.len;
            res.ll=y.ll+x.len,res.lr=y.lr;
            res.minv=y.minv;
        }
        else{
            res.ans=x.ans+y.ans-getans(x.lr)-getans(y.ll)+getans(x.lr+y.ll);
            res.len=x.len+y.len;
            res.ll=x.ll,res.lr=y.lr;
            res.minv=x.minv;
        }
        return res;
    }
};
struct seg{
    node t[4*N];
    void pushup(int x){
        t[x]=t[ls(x)]+t[rs(x)];
    }
    void build(int x,int le,int ri){
        if(le==ri){
            t[x].minv=a[le];
            t[x].len=1;
            return;
        }
        int mid=(le+ri)>>1;
        build(ls(x),le,mid),build(rs(x),mid+1,ri);
        pushup(x);
    }
    void modify(int x,int le,int ri,int p,int v){
        if(le==ri){
            t[x].minv=v;
            return;
        }
        int mid=(le+ri)>>1;
        if(p<=mid)modify(ls(x),le,mid,p,v);
        else modify(rs(x),mid+1,ri,p,v);
        pushup(x);
    }
    node query(int x,int le,int ri,int ql,int qr){
        if(ql<=le&&qr>=ri)return t[x];
        int mid=(le+ri)>>1;
        node res={0,0,0,0,inf};
        if(ql<=mid)res=res+query(ls(x),le,mid,ql,qr);
        if(qr>mid)res=res+query(rs(x),mid+1,ri,ql,qr);
        return res;
    }
}T;
int main(){
    read(n),read(q);
    rep(i,1,n)
        read(a[i]);
    T.build(1,1,n);
    while(q--){
        int op,l,r;
        read(op),read(l),read(r);
        if(op==1)T.modify(1,1,n,l,r),a[l]=r;
        else{
            if(l==r){
                if(a[l]==0)puts("0");
                else puts("1");
                continue;
            }
            node res=T.query(1,1,n,l,r);
            if(res.minv!=0&&(r-l+1)&1){
                printf("%d\n",r-l+1);
                continue;
            }
            int ans=res.ans-getans(res.ll)-getans(res.lr)+getans(res.ll+res.lr);
            printf("%d\n",ans);
        }
    }
    return 0;
}
```
