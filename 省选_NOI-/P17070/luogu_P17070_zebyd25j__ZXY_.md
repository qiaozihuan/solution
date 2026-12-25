设三边长度 $a=t-1$，$b=t$，$c=t+1$。  
得到三角形半周长 $p=\frac{(t-1)+t+(t+1)}{2}=\frac{3t}{2}$，带入海伦面积公式，得：
$$
S=\sqrt{p(p-a)(p-b)(p-c)}\\
$$
$$
\small S=\sqrt{\frac{3t}{2}\cdot \frac{t+2}{2}\cdot \frac{t}{2}\cdot \frac{t-2}{2}}=\sqrt{\frac{3t^2(t^2-4)}{16}}=\frac{t}{4} \sqrt{3(t^2-4)}
$$
因 $S\in \mathbb Z$，故 $\sqrt{3(t^2-4)}$ 必是有理数。  
因根号内为整数，所以 $3(t^2-4)=k^2,k \in \mathbb Z$，说明 $3∣k$，设 $k=3x$：
$$
9x^2=3(t^2-4)\to 3x^2=t^2-4\to t^2-3x^2=4
$$
对于形如 $X^2-DY^2=4$ 的佩尔方程，所有解可由基础解乘 $(u+v\sqrt{D})$ 生成。  

若 $(t,x)$ 是一组解，则下一组解满足：  
$t' + x'\sqrt{3} = (t + x\sqrt{3})(2+\sqrt{3})$   
展开右侧：
$$
(t+x\sqrt3)(2+\sqrt3)=
2t + t\sqrt3 + 2x\sqrt3 + 3x \\
=(2t+3x) + (t+2x)\sqrt3
$$
对比左右有理、无理部分，得到线性递推：
$$
t_{i+1} = 2\,t_i + 3\,x_i \\
x_{i+1} = t_i + 2\,x_i
$$
消去 $x$ 得到只关于 $t$ 的二阶线性递推：  
由递推式：
$t_{i+1}=2t_i+3x_i,\quad t_i=2t_{i-1}+3x_{i-1},\quad x_i = t_{i-1}+2x_{i-1}$，  
推导得：
${t_{i+1} = 4\,t_i - t_{i-1}}$。  
然后以此递推式推出所有位数小于 $31$ 位的 $t$，二分求解答案即可。  
```
#include<bits/stdc++.h>
#define str string
using namespace std;
const int N=105;
vector<str>ans;
char s[100];
int x[N],y[N],tmpans[N];
str mul(str x){
    memset(s,0,sizeof s);
    int len=x.size();
    for(int i=0;i<len;i++) s[i+1]=x[i];
    int c=0;str res;
    for(int i=len;i>=1;i--){
        int v=s[i]-'0';
        int num=v*4+c;
        res+=(num%10)+'0';
        c=num/10;
    }
    if(c) res+=c+'0';
    reverse(res.begin(),res.end());
    return res;
}
str jian(str A,str B){
    memset(x,0,sizeof x);
    memset(y,0,sizeof y);
    memset(tmpans,0,sizeof tmpans);
    int s1=A.size(),s2=B.size();
    for(int i=1;i<=s1;i++)x[i]=A[s1-i]-'0';
    for(int i=1;i<=s2;i++)y[i]=B[s2-i]-'0';
    int s3=max(s1,s2);
    for(int i=1;i<=s3;i++){
        if(x[i]<y[i]){
            x[i+1]--;
            x[i]+=10;
        }
        tmpans[i]=x[i]-y[i];
    }
    while(s3>0&&!tmpans[s3])s3--;
    string res;
    if(s3<1)return "0";
    for(int i=s3;i>=1;i--)res+=char(tmpans[i]+'0');
    return res;
}
void init(){
    str t1="4",t2="14";
    ans.push_back(t1);
    ans.push_back(t2);
    str now;
    while(1){
        str four=mul(t2);
        now=jian(four,t1);
        ans.push_back(now);
        //cout<<now<<endl;
        if(now.size()>30)break;
        str tmp=t2;
        t2=now;
        t1=tmp;
    }
}
bool cmp(str a,str b){
    if(a.size()!=b.size())return a.size()>b.size();
    return a>b;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    init();
    int T;
    cin>>T;
    while(T--){
        string n;
        cin>>n;
        int l=0,r=ans.size()-1;
        str ret="-1";
        while(l<=r){
            int mid=(l+r)>>1;
            if(!cmp(n,ans[mid])){
                ret=ans[mid];
                r=mid-1;
            }else l=mid+1;
        }
        cout<<ret<<'\n';
    }
    return 0;
}
```
备注：此文章使用 AI 进行润色，但保证作者的贡献远大于 AI。
