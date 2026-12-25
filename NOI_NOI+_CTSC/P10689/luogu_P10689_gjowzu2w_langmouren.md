# FHQ Treap

本题数据范围 $1 \times 10^5$，适用单次操作复杂度 $\log n$ 级的方法，阅读题目后发现有“区间翻转”操作，这是平衡树的常见 trick，故本题使用平衡树。

## ADD 操作

维护一个 $lzy\_add$ 懒标记，每次将需要修改的区间分割出来，维护根节点的懒标记，再合并。

下传时加上懒标记的值，并维护懒标记

## REVERSE 操作

维护一个 $lzy\_rev$ 懒标记，每次将需要修改的区间分割出来，维护根节点的懒标记，再合并。

下传时交换当前节点的左右儿子，并维护懒标记。

## REVOLVE 操作

可以发现，操作 $k$ 次就是将区间右边的 $k$ 个数与左边剩下的数调换位置，直接将 $k$ 对区间长度取模，然后将区间分割后按需合并即可。

## INSERT 和 DELETE 操作

正常的 FHQ Treap 基本操作。

## MIN 操作

维护一个 $mn$ 值，向上合并时更新，对左右儿子及自己的值取最小值。

## 代码
::::info[完整代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int MN=2e5+10;
const int INF=0x3f3f3f3f;
struct Tre{
    int left,right;
    int val,rnd,sz,mn;
    int lzy_add,lzy_rev;
}tre[MN];
int n,m,tot,root;

int clone(int k){
    int tmp=++tot;
    tre[tmp].sz=1;
    tre[tmp].val=k;
    tre[tmp].rnd=rand();
    tre[tmp].mn=k;
    return tmp;
}

void pushup(int p){
    int left=tre[p].left,right=tre[p].right;

    tre[p].sz=tre[left].sz+tre[right].sz+1;
    tre[p].mn=min({tre[p].val,left==0?INF:tre[left].mn,right==0?INF:tre[right].mn});
}

void pushdown(int p){
    int left=tre[p].left,right=tre[p].right;

    if(tre[p].lzy_add){
        if(left){
            tre[left].lzy_add+=tre[p].lzy_add;
            tre[left].val+=tre[p].lzy_add;
            tre[left].mn+=tre[p].lzy_add;
        }

        if(right){
            tre[right].lzy_add+=tre[p].lzy_add;
            tre[right].val+=tre[p].lzy_add;
            tre[right].mn+=tre[p].lzy_add;
        }

        tre[p].lzy_add=0;
    }

    if(tre[p].lzy_rev){
        if(left) tre[left].lzy_rev^=1;
        if(right) tre[right].lzy_rev^=1;

        swap(tre[p].left,tre[p].right);

        tre[p].lzy_rev=0;
    }
}

void split(int p,int &x,int &y,int k){
    if(!p){
        x=y=0;
        return;
    }

    pushdown(p);
    if(tre[tre[p].left].sz<k){
        x=p;
        split(tre[p].right,tre[p].right,y,k-tre[tre[p].left].sz-1);
    }else{
        y=p;
        split(tre[p].left,x,tre[p].left,k);
    }
    pushup(p);
}

int merge(int x,int y){
    if(!x || !y) return x+y;
    
    if(tre[x].rnd<tre[y].rnd){
        pushdown(x);
        tre[x].right=merge(tre[x].right,y);
        pushup(x);
        return x;
    }else{
        pushdown(y);
        tre[y].left=merge(x,tre[y].left);
        pushup(y);
        return y;
    }
}

void insert(int pos,int k){
    int x,y,z;
    split(root,x,y,pos);
    z=clone(k);
    root=merge(merge(x,z),y);
}

void del(int pos){
    int x,y,z;
    split(root,x,y,pos);
    split(x,x,z,pos-1);
    root=merge(x,y);
}

void add(int l,int r,int k){
    int x,y,z;
    split(root,x,y,r);
    split(x,x,z,l-1);
    
    tre[z].lzy_add+=k;
    tre[z].mn+=k;
    tre[z].val+=k;

    root=merge(merge(x,z),y);
}

void reverse(int l,int r){
    int x,y,z;
    split(root,x,y,r);
    split(x,x,z,l-1);

    tre[z].lzy_rev^=1;

    root=merge(merge(x,z),y);
}

void revolve(int l,int r,int k){
    int x,y,z,o;
    k%=r-l+1;
    split(root,x,y,r);
    split(x,x,z,l-1);
    split(z,z,o,tre[z].sz-k);
    z=merge(o,z);
    root=merge(merge(x,z),y);
}

int ask(int l,int r){
    int x,y,z,ans;
    split(root,x,y,r);
    split(x,x,z,l-1);
    ans=tre[z].mn;
    root=merge(merge(x,z),y);

    return ans;
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    rand();

    cin>>n;

    for(int i=1;i<=n;i++){
        int tmp;
        cin>>tmp;
        insert(i-1,tmp);
    }

    cin>>m;

    for(int i=1;i<=m;i++){
        char op[8];
        int x,y,k;
        cin>>op;

        if(op[0]=='A'){
            cin>>x>>y>>k;
            add(x,y,k);
        }else if(op[0]=='M'){
            cin>>x>>y;
            cout<<ask(x,y)<<"\n";
        }else if(op[0]=='I'){
            cin>>x>>k;
            insert(x,k);
        }else if(op[0]=='D'){
            cin>>x;
            del(x);
        }else if(op[3]=='E'){
            cin>>x>>y;
            reverse(x,y);
        }else{
            cin>>x>>y>>k;
            revolve(x,y,k);
        }
    }
    return 0;
}
```

::::
