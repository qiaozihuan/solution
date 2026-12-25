我们考虑维护一个 $f_i$，表示以 $i$ 为左端点的区间的个数。

考虑依次加入有区间，对于新加入一个数 $a_i$，显然会对 $(last_{a_i},i]$ 造成影响，并且是新加入的答案是反转他们的颜色个数为奇数/偶数的数量。

考虑如何取维护这个东西，感觉可以用矩阵来维护，设 $sum_0,sum_1,ans$ 表示偶数个数，奇数个数，答案，则有：
$$
\begin{bmatrix}
sum_0 & sum_1 & ans
\end{bmatrix}
\times 
\begin{bmatrix}
0 & 1 & 1\\
1 & 0 & 0\\
0 & 0 & 1
\end{bmatrix}
$$
对于 $[1,last_{a_i}]$ ，以其为左端点的区间的数量的奇偶性不变，则有：
$$
\begin{bmatrix}
sum_0 & sum_1 & ans
\end{bmatrix}
\times 
\begin{bmatrix}
1 & 0 & 0\\
0 & 1 & 1\\
0 & 0 & 1
\end{bmatrix}
$$
注意，还要继承之前的答案。

线段树维护一下区间乘法以及统计区间和即可。

初始状态为：
$$
\begin{bmatrix}
1 & 0 & 0
\end{bmatrix}
$$
注意卡常，详见代码。

```c++
#include<cstdio>
#include<vector>

#define mid ((l+r)>>1)
static char buf[1000000],*p1=buf,*p2=buf,obuf[1000000],*p3=obuf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
#define putchar(x) (p3-obuf<1000000)?(*p3++=x):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=x)
template<typename dy> dy abs(dy x){return x>0?x:-x;}
template<typename dy> dy max(dy x,dy y){return x>y?x:y;}
template<typename dy> dy min(dy x,dy y){return x<y?x:y;}
template<typename dy> void swap(dy &x,dy &y){x^=y;y^=x;x^=y;}
template<typename dy>
void read(dy &x){
    x=0;int f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')x=x*10+c-'0',c=getchar();
    x*=f;
}
template<typename dy>
void write(dy x){
    if(x<0){putchar('-');x=-x;}
    if(x>9) write(x/10);
    putchar(x%10+48);
}
void write(char x){putchar(x);}
void read(char t[]){
    char *s=t;
    while((*s=getchar())==' '||*s=='\n');
    while((*++s=getchar())!=' '&&*s!='\n'&&*s!=EOF);
    *s=0;
}
// template<typename dy,typename... Args> void read(dy &x,Args &...args){read(x);read(args...);}
// template<typename dy,typename... Args> void write(dy &x,Args &...args){write(x);write(args...);}

const int N=1e6+1;


struct pii{
    int fi,se;
    pii(int a=0,int b=0){
    	fi=a;se=b;
    }
};
struct matrix{
    int a00,a01,a10,a11;
    long long a02,a12,a22;
    matrix operator + (const matrix &y)const{
        matrix z;
        z.a00=z.a01=z.a10=z.a11=0;z.a02=z.a12=z.a22=0;
        z.a00=(a00+y.a00);
        z.a01=(a01+y.a01);
        z.a02=(a02+y.a02);
        return z;
    }
    matrix operator * (const matrix &y)const{
        matrix z;
        z.a22=a22*y.a22;
        z.a10=a10*y.a00+a11*y.a10;
        z.a11=a10*y.a01+a11*y.a11;
        z.a12=a10*y.a02+a11*y.a12+a12*y.a22;
        z.a00=a00*y.a00+a01*y.a10;
        z.a01=a00*y.a01+a01*y.a11;
        z.a02=a00*y.a02+a01*y.a12+a02*y.a22;
        return z;
    }
    bool operator == (const matrix &y)const{
        return !((a00^y.a00)||(a01^y.a01)||(a02^y.a02)||(a10^y.a10)||(a11^y.a11)||(a12^y.a12)||(a22^y.a22));
    }
}A,B,C,D;
int n,q,a[N];
struct node{
	int nt;pii x;
}b[N];
int head[N],at;
void add(int l,int r,int i){
	b[++at].nt=head[r],head[r]=at,b[at].x=pii(l,i);
}
long long out[N];
int last[N];
matrix ans[N<<2],lazy[N<<2];
int opt;long long sum;
void push_down(int k){
    if(lazy[k]==D) return;
    if(lazy[k<<1]==D) lazy[k<<1]=lazy[k];
    else lazy[k<<1]=lazy[k<<1]*lazy[k];
    ans[k<<1]=ans[k<<1]*lazy[k];
    if(lazy[k<<1|1]==D) lazy[k<<1|1]=lazy[k];
    else lazy[k<<1|1]=lazy[k<<1|1]*lazy[k];
    ans[k<<1|1]=ans[k<<1|1]*lazy[k];
    lazy[k]=D;
}
void build(int k,int l,int r){
    lazy[k]=D;
    if(l==r){
        ans[k]=A;
        return;
    }
    build(k<<1,l,mid);build(k<<1|1,mid+1,r);
    ans[k]=ans[k<<1]+ans[k<<1|1];
}
void change(int k,int l,int r,int x,int y){
    if(x<=l&&r<=y){
        if(opt) ans[k]=ans[k]*B,lazy[k]=lazy[k]*B;
        else ans[k]=ans[k]*C,lazy[k]=lazy[k]*C;
        return;
    }
    push_down(k);
    if(x<=mid) change(k<<1,l,mid,x,y);
    if(y>mid) change(k<<1|1,mid+1,r,x,y);
    ans[k]=ans[k<<1]+ans[k<<1|1];
}
void ask(int k,int l,int r,int x,int y){
    if(x<=l&&r<=y){
        sum+=ans[k].a02;    
        return;
    }
    push_down(k);
    if(x<=mid) ask(k<<1,l,mid,x,y);
    if(y>mid) ask(k<<1|1,mid+1,r,x,y);
}
int main(){
    read(n);
    for(int i=1;i<=n;i=-~i) read(a[i]);
    read(q);
    int l,r;
    for(int i=1;i<=q;i=-~i){
        read(l);read(r);
    	add(l,r,i);
    }
    A.a00=1;
    B.a01=B.a02=B.a10=B.a22=1;
    C.a00=C.a11=C.a22=C.a12=1;
    D.a00=D.a11=D.a22=1;
    build(1,1,n);
    for(int i=1;i<=n;i=-~i){
        opt=1;change(1,1,n,last[a[i]]+1,i);
        if(last[a[i]]) opt=0,change(1,1,n,1,last[a[i]]);
        last[a[i]]=i;
        for(int j=head[i];j;j=b[j].nt){
        	auto [fi,se]=b[j].x;
        	sum=0;ask(1,1,n,fi,i);
            out[se]=sum;
        }
    }
    for(int i=1;i<=q;i=-~i) write(out[i]),putchar('\n');
    fwrite(obuf,p3-obuf,1,stdout);
    return 0;   
}
```
