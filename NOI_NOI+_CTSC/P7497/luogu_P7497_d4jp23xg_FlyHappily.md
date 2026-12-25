# [P7497 四方喝彩](https://www.luogu.com.cn/problem/P7497)
~~第一道紫题祭。~~
## subtask 1：25pts
### 解法
暴力。
### 代码
::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int n,m,a[200005],locked[200005];     //注意locked不能是bool
vector<pair<int,int>> v[200005];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=m;i++){
        int op,l,r,x;
        cin>>op>>l>>r;
        if(op<=3)cin>>x;
        int ans=0;
        for(int j=l;j<=r;j++){
            switch(op){
                case 1:
                    if(!locked[j])
                        a[j]=(a[j]+x)%mod;
                    break;
                case 2:
                    if(!locked[j])
                        a[j]=a[j]*x%mod;
                    break;
                case 3:
                    locked[j]++;
                    break;
                case 4:
                    ans=(ans+a[j])%mod;
                    break;
            }
        }
        if(op==4)cout<<ans<<endl;
        if(op==3)v[i+x].push_back({l,r});
        for(auto u:v[i])
            for(int j=u.first;j<=u.second;j++)
                locked[j]--;
    }
    return 0;
}
```
::::
[提交记录](https://www.luogu.com.cn/record/247235337)
## subtask2：8pts
### 解法
普通线段树一个。
### 代码
::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,a[200005];
const int mod=1000000007;
class node{
    int L,R,val;
    int lazy1,lazy2;
    node *lch,*rch;     //神秘の指针
    void push_up(){
        val=(lch->val+rch->val)%mod;
    }
    void set_val1(int x){     //加法
        val=(val+(R-L+1)*x%mod)%mod;
        lazy1=(lazy1+x)%mod;
    }
    void set_val2(int x){     //乘法
        val=val*x%mod;
        lazy1=lazy1*x%mod;
        lazy2=lazy2*x%mod;
    }
    void push_down(){
        if(L==R)return;
        rch->set_val2(lazy2);     //注意先乘后加
        rch->set_val1(lazy1);
        lch->set_val2(lazy2);
        lch->set_val1(lazy1);
        lazy1=0;lazy2=1;
    }
public:
    void build(int l,int r){
        val=lazy1=0;
        L=l,R=r,lazy2=1;
        if(l==r){
            val=a[l];
            return;
        }
        lch=new node;
        rch=new node;
        int mid=(l+r)/2;
        lch->build(l,mid);
        rch->build(mid+1,r);
        push_up();
    }
    void update(int op,int l,int r,int x){
        push_down();
        if(L>r||R<l)
            return;
        else if(L>=l&&R<=r){
            switch(op){
                case 1:set_val1(x);break;
                case 2:set_val2(x);break;
            }
        }else{
            lch->update(op,l,r,x);
            rch->update(op,l,r,x);
            push_up();
        }
    }
    int query(int l,int r){
        push_down();
        if(L>r||R<l)
            return 0;
        else if(L>=l&&R<=r)
            return val%mod;
        else
            return (lch->query(l,r)+rch->query(l,r))%mod;
    }
}tree;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    tree.build(1,n);
    for(int i=1;i<=m;i++){
        int op,l,r,x;
        cin>>op>>l>>r;
        if(op<=2)
            cin>>x,tree.update(op,l,r,x);
        else
            cout<<tree.query(l,r)<<endl;
    }
    return 0;
}
```
::::
[提交记录](https://www.luogu.com.cn/record/247237792)
## subtask3：17pts
### 解法
树状数组一个。
### 代码
~~不想写，等更新吧。~~
## subtask4：50pts
重头戏来了。
### 解法
我们可以将操作 $3$ 分解成两个操作，分别是上锁和解锁，再分别维护没上锁的值、上锁的值、上锁的长度和是否整体上锁，然后这题就做出来了。

特别注意一下解锁时不能全部解锁，而是应该 push_up。  
再特别注意一下取余！（我就调了好久）
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,a[200005];
priority_queue<pair<int,pair<int,int>>,vector<pair<int,pair<int,int>>>,greater<pair<int,pair<int,int>>>> q;
const int mod=1000000007;
class node{
    int L,R,val,locked_val,locked_size,locked_cnt;
    int lazy1,lazy2;
    node *lch,*rch;     //神秘の指针
    void push_up(){
        if(!locked_cnt){
            val=(lch->val+rch->val)%mod;
            locked_val=(lch->locked_val+rch->locked_val)%mod;
            locked_size=lch->locked_size+rch->locked_size;
        }
    }
    void set_val1(int x){     //加法
        val=(val+(R-L+1-locked_size)*x%mod)%mod;
        lazy1=(lazy1+x)%mod;
    }
    void set_val2(int x){     //乘法
        val=val*x%mod;
        lazy1=lazy1*x%mod;
        lazy2=lazy2*x%mod;
    }
    void lock(){     //封锁
        if(locked_cnt++==0){
            locked_size=R-L+1;
            locked_val=(val+locked_val)%mod;
            val=0;
        }
    }
    void unlock(){     //解锁
        if(--locked_cnt==0){
            if(L==R){
                val=(val+locked_val)%mod;
                locked_val=0;
                locked_size=0;
            }else push_up();
        }
    }
    void push_down(){
        if(L==R)return;
        if(!rch->locked_cnt){
            rch->set_val2(lazy2);     //注意先乘后加
            rch->set_val1(lazy1);
        }
        if(!lch->locked_cnt){
            lch->set_val2(lazy2);
            lch->set_val1(lazy1);
        }
        lazy1=0;lazy2=1;
    }
public:
    void build(int l,int r){
        val=locked_val=locked_size=locked_cnt=lazy1=0;
        L=l,R=r,lazy2=1;
        if(l==r){
            val=a[l];
            return;
        }
        lch=new node;
        rch=new node;
        int mid=(l+r)/2;
        lch->build(l,mid);
        rch->build(mid+1,r);
        push_up();
    }
    void update(int op,int l,int r,int x){
        push_down();
        if(L>r||R<l||(op<=2&&locked_cnt))
            return;
        else if(L>=l&&R<=r){
            switch(op){
                case 1:set_val1(x);break;
                case 2:set_val2(x);break;
                case 3:lock();break;
                case 4:unlock();break;
            }
        }else{
            lch->update(op,l,r,x);
            rch->update(op,l,r,x);
            push_up();
        }
    }
    int query(int l,int r){
        push_down();
        if(L>r||R<l)
            return 0;
        else if(L>=l&&R<=r)
            return (val+locked_val)%mod;
        else
            return (lch->query(l,r)+rch->query(l,r))%mod;
    }
}tree;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    tree.build(1,n);
    for(int i=1;i<=m;i++){
        int op,l,r,x;
        cin>>op>>l>>r;
        if(op<=2)
            cin>>x,tree.update(op,l,r,x);
        else if(op==3){
            cin>>x;
            tree.update(3,l,r,0);
            q.push({i+x,{l,r}});
        }
        else
            cout<<tree.query(l,r)<<endl;
        while(q.size()&&i==q.top().first){
            tree.update(4,q.top().second.first,q.top().second.second,0);
            q.pop();
        }
    }
    return 0;
}
```
[提交记录](https://www.luogu.com.cn/record/247077448)
