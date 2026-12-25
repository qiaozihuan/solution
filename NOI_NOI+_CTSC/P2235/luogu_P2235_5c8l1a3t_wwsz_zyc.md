[题目传送门](https://www.luogu.com.cn/problem/P2235)
## 思路
首先，由题目中出现的 $2$ 和 $4$ 大胆推测二进制方面的规律，发现只要这个数的二进制是对称的，那么就满足条件。

设这个二进制数有 $n$ 位。

我们来构造满足条件的二进制数：显然，我们只要确定二进制数的一半 $\frac{n}{2}$（当 $n$ 为偶数时）或 $\frac{n}{2} + 1$（当 $n$ 为奇数时），则由对称性，另一半也就确定了。

我们先不考虑构造的二进制为 $n$ 位的。然后我们发现，$1$ 位的与 $2$ 位的、$3$ 位的与 $4$ 位的等二进制数它们的满足条件的方法数是一样的。
::::info[证明]{open}
设两个二进制数分别为 $2n$ 和 $2n - 1$ 位的，$2n$ 位的二进制数只要确定 $n$ 位，而 $2n - 1$ 位的二进制数也只要确定如下式子：
$$
\frac{2n - 1}{2} + 1 = n
$$
即它们所要确定的二进制数位数相等。
::::
设
$$
m = \frac{n - 1}{2}
$$
则当 $n$ 为偶数时（$n − 1$ 为奇数），满足条件的二进制数且位数小于 $n$ 的一共有 $2^m \times 2 + 2^m - 2$个，奇数时为 $2^m - 2$ 个。

下面来考虑位数正好为 $n$ 时的情况。首先，若 $n$ 为奇数可以把它看做 $n + 1$ 来处理。若当前正考虑第 $k$ 位，若它为 $1$ 那么我们构造一个二进制数——第 $k$ 位为 $0$，前 $k - 1$ 位与这个数相同，那么后面的数字可以任意取；否则不管。但这样的话，我们就忽略了一种情况，那就是可以取 $1$ 的时候。因此，当从中间数起，右边的第一个与左边对应不相同的数字为 $a$，它对应的数字为 $b$，若 $a > b$ 或者不存在这样的 $a$ 和 $b$ 则方案数加 $1$。
### 代码
勿抄，否则有棕名危险。
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N=1005;
char s[N];int n;
template<class T>inline bool cmax(T&a,const T&b){return a<b?a=b,1:0;}
struct node{
    int s[N];
    void clear(){
        memset(s,0,sizeof(s));
    }
    void operator =(int val){
        clear();
        while(val){
            s[++s[0]]=val%10,val/=10;
        }
    }
    void operator =(const char *str){
        int len=strlen(str);
        s[0]=len;
        for(int i=0;i<len;++i) s[s[0]-i]=str[i]-'0';
    }
    void maintain(){
        for(int i=1;i<=s[0];++i) if(s[i]>9) s[i+1]+=s[i]/10,s[i]%=10;
        while(s[s[0]+1]){
            ++s[0],s[s[0]+1]=s[s[0]]/10,s[s[0]]%=10;
        }
    }
    void operator +=(const int &a){
        s[1]+=a,maintain();
    }
    void operator +=(node a){
        cmax(s[0],a.s[0]);
        for(int i=1;i<=s[0];++i) s[i]+=a.s[i];
        maintain();
    }
    void operator -=(const int &a){
        int i=1;s[i]-=a;
        while(s[i]<0){
            while(s[i]<0) s[i]+=10,--s[i+1];
            ++i;
        }
        if(!s[s[0]]) --s[0];
    }
    int mod(){
        return s[1]&1;
    }
    void div(){
        for(int i=s[0];i;--i){
            if(i>1&&s[i]&1) s[i-1]+=10;
            s[i]>>=1;
        }
        if(!s[s[0]]) --s[0];
    }
    void mul(){
        for(int i=1;i<=s[0];++i) s[i]*=2;
        maintain();
    }
    void print(){
        for(int i=s[0];i;--i) printf("%d",s[i]);
    }
}ans,res,num;
int b[N*N];
int main(){
    //freopen("testdata.in","r",stdin);
    scanf("%s",s);
    num=s;
    n=0;
    while(num.s[0]){
        b[n++]=num.mod(),num.div();
    }
    if(n>1){
        int mid=(n-1)>>1;
        ans=3-(n&1);
        for(int i=0;i<mid;++i) ans.mul();
        ans-=2;
        res.clear();
        for(int i=n-2;i>=n-mid-1;--i) res.mul(),res+=b[i];
        bool flag=true;
        for(int i=mid;~i;--i) if(b[i]!=b[n-i-1]){flag=(b[i]>b[n-i-1]);break;}
        if(flag) res+=1;
        ans+=res;
    }else ans=n;
    ans.print();
    return 0;
}
