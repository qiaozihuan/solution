mmp，模拟赛进场把 T2 秒了，不会 T1？

哇这个匹配看着就 hall 定理，容易发现只有前缀有用，因为一个点的排名意味着这个点至少能够拿下所有比他矮的人的椅子，hall 定理是求并，如果有人能把他椅子坐了，那就圆满了，如果没有，就需要这个人去坐别人椅子。

我们把这个条件写下来，别人把第 $i$ 个人椅子坐了，也就是存在 $j$ 使得 $b_i<a_j<a_i$，他坐别人椅子，也就是存在 $k$ 使得 $b_k<a_i<a_k$，考虑求出左边和右边第一个满足这样条件的位置（扫几遍就行），对于第 $i$ 个点，我们认为左边第一个是 $L$，右边第一个是 $R$ 就行了。

然后考虑怎么判定区间是否合法，容易发现对于一个点，只要满足包含其 $L$ 或包含其 $R$，他就一定能凑够椅子然后满足 hall 定理的条件，换句话说只要存在一个 $L_i,R_i$ 满足在这个 $i$ 在询问区间内且 $[L,R]$ 严格包含询问区间，他就寄了。

怎么求嘞，树套树，两个 log，非常垃圾，考虑离线询问，排序双指针消掉 $R$，丢到线段树上消掉 $i$，问题就是 $L$ 的限制，我们只关心可行性问题，所以只需要求出区间的 $L$ 的最小值符不符合条件就行了。

时间复杂度 $O(n\log n)$，还算好写。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
int a[500005];
int b[500005];
int L[500005],R[500005];
int rnka[1000005];
struct node{
    int lt,rt,id;
    bool friend operator < (const node &a,const node &b){
        return a.rt>b.rt;
    }
}Q[500005],A[500005];
class SegMaxTree{
    public:
    int Tree[1000005<<2];
    void pushup(int cur){
        Tree[cur]=max(Tree[cur<<1],Tree[cur<<1|1]);
        return;
    }
    void build(int cur,int lt,int rt){
        if(lt==rt){
            Tree[cur]=0;
            return;
        }
        int mid=lt+rt>>1;
        build(cur<<1,lt,mid);
        build(cur<<1|1,mid+1,rt);
        pushup(cur);
        return;
    }
    void update(int cur,int lt,int rt,int Q,int val){
        if(lt>Q||rt<Q)return;
        if(lt==rt){
            Tree[cur]=val;
            return;
        }
        int mid=lt+rt>>1;
        update(cur<<1,lt,mid,Q,val);
        update(cur<<1|1,mid+1,rt,Q,val);
        pushup(cur);
        return;
    }
    int query(int cur,int lt,int rt,int qx,int qy){
        if(lt>qy||rt<qx)return 0;
        if(lt>=qx&&rt<=qy)return Tree[cur];
        int mid=lt+rt>>1;
        return max(query(cur<<1,lt,mid,qx,qy),query(cur<<1|1,mid+1,rt,qx,qy));
    }
}Pmax;
class SegMinTree{
    public:
    int Tree[1000005<<2];
    void pushup(int cur){
        Tree[cur]=min(Tree[cur<<1],Tree[cur<<1|1]);
        return;
    }
    void build(int cur,int lt,int rt){
        if(lt==rt){
            Tree[cur]=n+1;
            return;
        }
        int mid=lt+rt>>1;
        build(cur<<1,lt,mid);
        build(cur<<1|1,mid+1,rt);
        pushup(cur);
        return;
    }
    void update(int cur,int lt,int rt,int Q,int val){
        if(lt>Q||rt<Q)return;
        if(lt==rt){
            Tree[cur]=val;
            return;
        }
        int mid=lt+rt>>1;
        update(cur<<1,lt,mid,Q,val);
        update(cur<<1|1,mid+1,rt,Q,val);
        pushup(cur);
        return;
    }
    int query(int cur,int lt,int rt,int qx,int qy){
        if(lt>qy||rt<qx)return n+1;
        if(lt>=qx&&rt<=qy)return Tree[cur];
        int mid=lt+rt>>1;
        return min(query(cur<<1,lt,mid,qx,qy),query(cur<<1|1,mid+1,rt,qx,qy));
    }
}Pmin;
class SegSumTree{
    public:
    int Tree[1000005<<2];
    void pushup(int cur){
        Tree[cur]=Tree[cur<<1]+Tree[cur<<1|1];
        return;
    }
    void build(int cur,int lt,int rt){
        if(lt==rt){
            Tree[cur]=0;
            return;
        }
        int mid=lt+rt>>1;
        build(cur<<1,lt,mid);
        build(cur<<1|1,mid+1,rt);
        pushup(cur);
        return;
    }
    void update(int cur,int lt,int rt,int Q,int val){
        if(lt>Q||rt<Q)return;
        if(lt==rt){
            Tree[cur]=val;
            return;
        }
        int mid=lt+rt>>1;
        update(cur<<1,lt,mid,Q,val);
        update(cur<<1|1,mid+1,rt,Q,val);
        pushup(cur);
        return;
    }
    void updR(int cur,int lt,int rt,int qx,int qy,int val){
        if(!Tree[cur])return;
        if(rt<qx||lt>qy)return;
        if(lt==rt){
            R[rnka[lt]]=min(R[rnka[lt]],val);
            Tree[cur]=0;
            return;
        }
        int mid=lt+rt>>1;
        updR(cur<<1,lt,mid,qx,qy,val);
        updR(cur<<1|1,mid+1,rt,qx,qy,val);
        pushup(cur);
    }
    void updL(int cur,int lt,int rt,int qx,int qy,int val){
        if(!Tree[cur])return;
        if(rt<qx||lt>qy)return;
        if(lt==rt){
            L[rnka[lt]]=max(L[rnka[lt]],val);
            Tree[cur]=0;
            return;
        }
        int mid=lt+rt>>1;
        updL(cur<<1,lt,mid,qx,qy,val);
        updL(cur<<1|1,mid+1,rt,qx,qy,val);
        pushup(cur);
    }
}Psum;
bool ans[500005];
int main(){
    // freopen("b.in","r",stdin);
    // freopen("b.out","w",stdout);
    scanf("%d",&n);
    for(int i=1;i<=n;i++){
        scanf("%d",&a[i]);
        rnka[a[i]]=i;
    }
    for(int i=1;i<=n;i++){
        scanf("%d",&b[i]);
    }
    for(int i=1;i<=n;i++){
        L[i]=0,R[i]=n+1;
    }
    Pmax.build(1,1,n*2);
    for(int i=1;i<=n;i++){
        L[i]=max(Pmax.query(1,1,n*2,b[i],a[i]),L[i]);
        Pmax.update(1,1,n*2,a[i],i);
    }
    Pmin.build(1,1,n*2);
    for(int i=n;i>=1;i--){
        R[i]=min(Pmin.query(1,1,n*2,b[i],a[i]),R[i]);
        Pmin.update(1,1,n*2,a[i],i);
    }
    Psum.build(1,1,n*2);
    for(int i=1;i<=n;i++){
        Psum.updR(1,1,n*2,b[i],a[i],i);
        Psum.update(1,1,n*2,a[i],1);
    }
    Psum.build(1,1,n*2);
    for(int i=n;i>=1;i--){
        Psum.updL(1,1,n*2,b[i],a[i],i);
        Psum.update(1,1,n*2,a[i],1);
    }
    int q;
    scanf("%d",&q);
    for(int i=1;i<=q;i++){
        int lt,rt;
        scanf("%d%d",&lt,&rt);
        Q[i]=node{lt,rt,i};
    }
    for(int i=1;i<=n;i++){
        A[i]=node{L[i],R[i],i};
    }
    sort(Q+1,Q+1+q);
    sort(A+1,A+1+n);
    int pos=1;
    Pmin.build(1,1,n);
    for(int i=1;i<=q;i++){
        while(pos<=n&&A[pos].rt>Q[i].rt){
            Pmin.update(1,1,n,A[pos].id,A[pos].lt);
            pos++;
        }
        if(Pmin.query(1,1,n,Q[i].lt,Q[i].rt)<Q[i].lt)ans[Q[i].id]=false;
        else ans[Q[i].id]=true;
    }
    for(int i=1;i<=q;i++){
        if(ans[i]){
            puts("Yes");
        }
        else{
            puts("No");
        }
    }
    return 0;
}

```
