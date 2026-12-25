容易列出转移矩阵 $A$ 和初态向量 $\textbf{x}$。将题目所求形式化地写出

$$\sum_{L<i<R}(A^{a_{i-1}+1}\textbf{x})(A^{a_{i+1}-1}\textbf{x})^{\mathsf{T}}$$

考虑到 $(AB)^\mathsf{T}=B^\mathsf{T}A^\mathsf{T}$，于是有：

$$\sum_{L<i<R}A^{a_{i-1}+1}(\textbf{x}\textbf{x}^{\mathsf{T}}){A^\mathsf{T}}^{a_{i+1}-1}$$

容易用线段树维护。


```cpp
#include<bits/stdc++.h>
#define ls mid<<1
#define rs mid<<1|1
using namespace std;
using ll=long long;
const int N=3e5+3,P=1e9+7;
static inline int up(int x,int y){return x+y>=P?x+y-P:x+y;}
ll fp(ll a,ll b=P-2){ll ans=1;for(;b;b>>=1,a=a*a%P)if(b&1)ans=ans*a%P;return ans;}
struct Mat{
    int a[3][3];
    Mat(){memset(a,0,sizeof(a));}
    int*operator[](int i){return a[i];}
    const int *operator[](int i)const{return a[i];}
    friend Mat operator*(const Mat &x,const Mat &y){
        Mat z;
        for(int i=0;i<3;++i)
            for(int j=0;j<3;++j)
                for(int k=0;k<3;++k)
                    z[i][j]=(z[i][j]+1ll*x[i][k]*y[k][j])%P;
        return z;
    }
    friend Mat operator+(const Mat &x,const Mat &y){
        Mat z;
        for(int i=0;i<3;++i)
            for(int j=0;j<3;++j)
                z[i][j]=up(x[i][j],y[i][j]);
        return z;
    }
    friend Mat trans(Mat x){
        for(int i=0;i<3;++i)
            for(int j=i+1;j<3;++j)
                swap(x[i][j],x[j][i]);
        return x;
    }
    void out(){
        for(int i=0;i<3;++i,puts(""))
            for(int j=0;j<3;++j)printf("%d ",a[i][j]);
    }
};
Mat tag_L[N<<1],tag_R[N<<1],t[N<<1];
Mat del,A,B,INV_A,I;
bitset<N<<1>has_L,has_R;
int n,q;
int a[N];
Mat operator^(Mat a,ll b){Mat ans=I;for(;b;b>>=1,a=a*a)if(b&1)ans=ans*a;return ans;}
void fix1(int p,const Mat &k){
    t[p]=k*t[p];
    if(!has_L[p])has_L[p]=1,tag_L[p]=k;
    else tag_L[p]=k*tag_L[p];
}
void fix2(int p,const Mat &k){
    t[p]=t[p]*k;
    if(!has_R[p])has_R[p]=1,tag_R[p]=k;
    else tag_R[p]=tag_R[p]*k;
}
void push_down(int p,int mid){
    if(has_L[p]){
        fix1(ls,tag_L[p]);
        fix1(rs,tag_L[p]);
        has_L[p]=0;
    }
    if(has_R[p]){
        fix2(ls,tag_R[p]);
        fix2(rs,tag_R[p]);
        has_R[p]=0;
    }
}
void upd1(int x,int y,int l=2,int r=n-1,int p=1){
    if(x<=l&&r<=y)return fix1(p,del);
    int mid=l+r>>1;push_down(p,mid);
    if(x<=mid)upd1(x,y,l,mid,ls);
    if(y>mid)upd1(x,y,mid+1,r,rs);
    t[p]=t[ls]+t[rs];
}
void upd2(int x,int y,int l=2,int r=n-1,int p=1){
    if(x<=l&&r<=y)return fix2(p,del);
    int mid=l+r>>1;push_down(p,mid);
    if(x<=mid)upd2(x,y,l,mid,ls);
    if(y>mid)upd2(x,y,mid+1,r,rs);
    t[p]=t[ls]+t[rs];
}
int query(int x,int y,int l=2,int r=n-1,int p=1){
    if(x<=l&&r<=y)return t[p][0][0];
    int mid=l+r>>1;push_down(p,mid);
    if(y<=mid)return query(x,y,l,mid,ls);
    if(x>mid)return query(x,y,mid+1,r,rs);
    return up(query(x,y,l,mid,ls),query(x,y,mid+1,r,rs));
}
int op;
void build(int l=2,int r=n-1,int p=1){
    if(l==r){
        if(l!=n&&l!=1)
            if(op)t[p]=(A^(a[l-1]+1-1))*B*(trans(A)^(a[l+1]-1-1));
            else t[p]=(A^(a[l-1]+1-2))*B*(trans(A)^(a[l+1]-1-2));
        return;
    }
    int mid=l+r>>1;
    build(l,mid,ls);
    build(mid+1,r,rs);
    t[p]=t[ls]+t[rs];
}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>q>>x>>y;op=x;
    for(int i=1;i<=n;++i)cin>>a[i];
    if(x){
        A[0][0]=0;A[0][1]=1;A[0][2]=0;
        A[1][0]=x;A[1][1]=1;A[1][2]=y;
        A[2][0]=0;A[2][1]=0;A[2][2]=1;
        
        u=fp(x);v=P-u;w=1ll*(P-y)*u%P;
        INV_A[0][0]=v;INV_A[0][1]=u;INV_A[0][2]=w;
        INV_A[1][0]=1;INV_A[1][1]=0;INV_A[1][2]=0;
        INV_A[2][0]=0;INV_A[2][1]=0;INV_A[2][2]=1;
    
        B[0][0]=1;B[0][1]=2;B[0][2]=1;
        B[1][0]=2;B[1][1]=4;B[1][2]=2;
        B[2][0]=1;B[2][1]=2;B[2][2]=1;
        
        I[0][0]=I[1][1]=I[2][2]=1;
    }else{
        A[0][0]=1;A[0][1]=y;
        A[1][0]=0;A[1][1]=1;

        INV_A[0][0]=1;INV_A[0][1]=P-y;
        INV_A[1][0]=0;INV_A[1][1]=1;

        B[0][0]=4;B[0][1]=2;
        B[1][0]=2;B[1][1]=1;

        I[0][0]=I[1][1]=1;
    }
    build();string op;
    for(;q--;){
        cin>>op>>x>>y;
        if(op[0]=='p'){
            if(x+1<n)del=A,upd1(max(2,x+1),min(n-1,y+1));
            if(y-1>1)del=trans(A);upd2(max(2,x-1),min(n-1,y-1));
        }
        else if(op[0]=='m'){
            if(x+1<n)del=INV_A;upd1(max(2,x+1),min(n-1,y+1));
            if(y-1>1)del=trans(INV_A);upd2(max(2,x-1),min(n-1,y-1));
        }
        else if(y-x<2)puts("0");
        else printf("%d\n",query(x+1,y-1));
    }
    return 0;
}
```
