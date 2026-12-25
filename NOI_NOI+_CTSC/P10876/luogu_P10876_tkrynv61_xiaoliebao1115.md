水蓝。
## solution
首先要读对题目，题目当中线段可以在顶点相交，指的不是线段在顶点相交也算相交，而是指线段可以共用同一个顶点，就是顶点相交不算相交。

看到线段相交问题很容易套路性的转化成凸包。

假设凸包上共有 $x$ 个点，凸包内部共有 $y$ 个点。

先考虑凸包上，首先凸包本身有 $x$ 条边，加上中间给他划分三角形的 $x-3$ 条边，总共是 $x\times 2-3$ 条边，划分三角形有点类似于求解任意多边形面积的过程。

因为题目保证了其中任意三点不共线，所以每次遍历内部点，这个内部点一定属于一个三角形，并且三角形内部没有其他点，所以我们向这个三角形三个顶点连边。这样的话数量就是 $x\times 2-3+3\times y$。需要注意的是连向的三个顶点不一定是凸包上的点。

那么我们就不太严谨的证明了两个人的操作次数一定是不变的，因为 Alenka 先手，所以 $x\times 2-3+3\times y$ 是奇数 Alenka 赢，偶数 Bara 赢。

由于涉及到凸包，所以特判 $n\le 2$ 的情况。

最终的情况一定是三角剖分，若不是，一定还能继续连线。根据[欧拉公式](https://baike.baidu.com/item/%E6%AC%A7%E6%8B%89%E5%85%AC%E5%BC%8F/92066?fr=ge_ala)或[三角剖分](https://baike.baidu.com/item/%E4%B8%89%E8%A7%92%E5%89%96%E5%88%86/10390049?fr=ge_ala)可知一个多面体的三角剖分连边数一定相同，并且面数应该也是相同的。
## code
```cpp
const int nn=1e5+5;
int n,tp;
struct node{
    double x,y;
};
node p[nn],st[nn];
inline bool cmp(node l1,node l2){
    if(l1.x==l2.x) return l1.y<l2.y;
    return l1.x<l2.x;
}
inline double side(node a,node b,node p){
    node aa={b.x-a.x,b.y-a.y};
    node bb={p.x-a.x,p.y-a.y};
    return aa.x*bb.y-aa.y*bb.x;
}
inline double dis(node p1,node p2){
    return sqrt((p1.y-p2.y)*(p1.y-p2.y)+(p1.x-p2.x)*(p1.x-p2.x));
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n;
    if(n==1){
        cout<<"Bara"<<endl;
        return 0;
    }
    if(n==2){
        cout<<"Alenka"<<endl;
        return 0;
    }
    for(int i=1;i<=n;i++) cin>>p[i].x>>p[i].y;
    sort(p+1,p+n+1,cmp);
    st[0]=p[1],st[1]=p[2];
    tp=1;
    for(int i=3;i<=n;i++){
        while(tp&&side(st[tp-1],st[tp],p[i])<=0) tp--;
        st[++tp]=p[i];
    }
    st[++tp]=p[n-1];
    for(int i=n-2;i>=1;i--){
        while(tp&&side(st[tp-1],st[tp],p[i])<=0) tp--;
        st[++tp]=p[i];
    }
    int x=tp,y=n-tp;
    int s=(x<<1)-3+3*y;
    if(s%2==1) cout<<"Alenka"<<endl;
    else cout<<"Bara"<<endl;
    return 0;
}
```
