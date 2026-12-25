至今为止我写过的最长的大模拟。。。

其实也没啥重要的地方，% 就完事了。

几个坑点：

1. `function` 和 `callfunc` 要分开处理。
2. [见讨论。](https://www.luogu.com.cn/discuss/1129834)~~我是不会告诉你因为这个我浪费了两个小时的~~
3. 注意 `ret` 没有参数的情况。
4. 唔……尽量不要把一大块东西写在一起（不容易调）！

这是我第一次尝试写比较工程的代码（），令人惊奇的是只写了 4 个小时，调了 15 分钟（）

```cpp
#include<bits/stdc++.h>
using namespace std;
struct CPU{
	int R1,R2,R3,R4,E1,E2,E3,E4,Flag,Val,Ret,Line;
	int LINE;
	stack<int>sAddr1,sAddr2;
	int memory[16800000];
}Ktx65;
map<string,int>FuncTable;
enum{
	FUNCTION,
	CALLFUNC,
	UDEF,
	HLT,
	NOP,
	SET,
	JMP,
	JIF,
	CALL,
	RET,
	INV,
	ADD,
	SUB,
	MULT,
	IDIV,
	MOD,
	LSFT,
	RSFT,
	BAND,
	BOR,
	BXOR,
	LGR,
	LLS,
	LGE,
	LLE,
	LEQL,
	LAND,
	LOR,
	RINT,
	RCH,
	WINT,
	WCH
};
struct Commend{
	int opName;
	string Arg1,Arg2,Arg3;
	Commend(){
		opName=0;
		Arg1=Arg2=Arg3="";
	}
};
vector<Commend>Token;
string Code[50005];

void Tokenizer(int Line){
	Token.push_back(Commend());
	vector<int>CallFunc;
	for(int i=1;i<=Line;i++){
		stringstream Parser;
		Parser<<Code[i];
		Commend newCmd;
		string Opt,arg1,arg2,arg3;
		Parser>>Opt;
		if(Opt=="function"){
//			newCmd.opName=FUNCTION;
			newCmd.opName=SET;
			Parser>>arg1;
//			newCmd.Arg1=arg1;
			newCmd.Arg1=to_string(i);
			newCmd.Arg2="%line";
			FuncTable[arg1]=i;
		}
		else if(Opt=="callfunc"){
			CallFunc.push_back(i);
		}
		else if(Opt=="udef"){
			newCmd.opName=UDEF;
		}
		else if(Opt=="hlt"){
			newCmd.opName=HLT;
		}
		else if(Opt=="nop"){
			newCmd.opName=NOP;
		}
		else if(Opt=="set"){
			newCmd.opName=SET;
			Parser>>arg1>>arg2;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
		}
		else if(Opt=="jmp"){
			newCmd.opName=JMP;
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		else if(Opt=="jif"){
			newCmd.opName=JIF;
			arg2="%flag";
			Parser>>arg1>>arg2;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
		}
		else if(Opt=="call"){
			newCmd.opName=CALL;
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		else if(Opt=="ret"){
			newCmd.opName=RET;
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		else if(Opt=="inv"){
			newCmd.opName=INV;
			arg2="%val";
			Parser>>arg1>>arg2;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
		}
		else if(Opt=="add"){
			newCmd.opName=ADD;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="sub"){
			newCmd.opName=SUB;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="mult"){
			newCmd.opName=MULT;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="idiv"){
			newCmd.opName=IDIV;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="mod"){
			newCmd.opName=MOD;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="lsft"){
			newCmd.opName=LSFT;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="rsft"){
			newCmd.opName=RSFT;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="band"){
			newCmd.opName=BAND;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="bor"){
			newCmd.opName=BOR;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="bxor"){
			newCmd.opName=BXOR;
			arg3="%val";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="lgr"){
			newCmd.opName=LGR;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="lls"){
			newCmd.opName=LLS;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="lge"){
			newCmd.opName=LGE;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="lle"){
			newCmd.opName=LLE;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="leql"){
			newCmd.opName=LEQL;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="land"){
			newCmd.opName=LAND;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="lor"){
			newCmd.opName=LOR;
			arg3="%flag";
			Parser>>arg1>>arg2>>arg3;
			newCmd.Arg1=arg1;
			newCmd.Arg2=arg2;
			newCmd.Arg3=arg3;
		}
		else if(Opt=="rint"){
			newCmd.opName=RINT;
			arg1="%val";
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		else if(Opt=="rch"){
			newCmd.opName=RCH;
			arg1="%val";
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		else if(Opt=="wint"){
			newCmd.opName=WINT;
			arg1="%val";
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		else if(Opt=="wch"){
			newCmd.opName=WCH;
			arg1="%val";
			Parser>>arg1;
			newCmd.Arg1=arg1;
		}
		Token.push_back(newCmd);
	}
	for(int i:CallFunc){
		stringstream Parser;
		Parser<<Code[i];
		Commend newCmd;
		string Opt,arg1,arg2,arg3;
		Parser>>Opt;
//		newCmd.opName=CALLFUNC;
		newCmd.opName=CALL;
		Parser>>arg1;
//		newCmd.Arg1=arg1;
        newCmd.Arg1=to_string(FuncTable[arg1]);
        Token[i]=newCmd;
	}
}
int Note;
void Fixline(string &Line){
	string Fixline="";
	for(int i=0;i<Line.size();i++){
		if(Line[i]=='[')Note++;
		if(Note==0)Fixline+=Line[i];
		if(Line[i]==']')Note=max(0,Note-1);
	}
	Line=Fixline;
}
typedef void (*CmdFunction)(Commend);
bool isInt(string Memory){
	for(int i=0;i<Memory.size();i++)
		if(!isdigit(Memory[i]))
			return 0;
	return 1;
}
int Address(string Memory){
	if(isInt(Memory))return atoi(Memory.c_str());
	if(Memory[0]=='#')return Ktx65.LINE;
	if(Memory[0]=='%'){
		if(Memory=="%r1")return Ktx65.R1;
        if(Memory=="%r2")return Ktx65.R2;
        if(Memory=="%r3")return Ktx65.R3;
        if(Memory=="%r4")return Ktx65.R4;
        if(Memory=="%e1")return Ktx65.E1;
        if(Memory=="%e2")return Ktx65.E2;
        if(Memory=="%e3")return Ktx65.E3;
        if(Memory=="%e4")return Ktx65.E4;
        if(Memory=="%flag")return Ktx65.Flag;
        if(Memory=="%val")return Ktx65.Val;
        if(Memory=="%ret")return Ktx65.Ret;
        if(Memory=="%line")return Ktx65.Line;
	}
	else
        return Ktx65.memory[Address(Memory.substr(1))];
}
void setMemory(string Memory,int Num){
	if(Memory[0]=='%'){
		if(Memory=="%r1")Ktx65.R1=Num;
        if(Memory=="%r2")Ktx65.R2=Num;
        if(Memory=="%r3")Ktx65.R3=Num;
        if(Memory=="%r4")Ktx65.R4=Num;
        if(Memory=="%e1")Ktx65.E1=Num;
        if(Memory=="%e2")Ktx65.E2=Num;
        if(Memory=="%e3")Ktx65.E3=Num;
        if(Memory=="%e4")Ktx65.E4=Num;
        if(Memory=="%flag")Ktx65.Flag=Num;
        if(Memory=="%val")Ktx65.Val=Num;
        if(Memory=="%ret")Ktx65.Ret=Num;
        if(Memory=="%line")Ktx65.Line=Num;
	}
	else
        Ktx65.memory[Address(Memory.substr(1))]=Num;
}
void NoOp(Commend x){
	return;
}
void Halt(Commend x){
	exit(0);
}
void Set(Commend x){
	setMemory(x.Arg2,Address(x.Arg1));
}
void Inverse(Commend x){
	setMemory(x.Arg2,-Address(x.Arg1));
}
void Add(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)+Address(x.Arg2));
}
void Minus(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)-Address(x.Arg2));
}
void Multiply(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)*Address(x.Arg2));
}
void IntDivide(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)/Address(x.Arg2));
}
void Modulo(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)%Address(x.Arg2));
}
void LeftShift(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)<<Address(x.Arg2));
}
void RightShift(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)>>Address(x.Arg2));
}
void BitAnd(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)&Address(x.Arg2));
}
void BitOr(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)|Address(x.Arg2));
}
void BitXor(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)^Address(x.Arg2));
}
void Greater(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)>Address(x.Arg2));
}
void Less(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)<Address(x.Arg2));
}
void GreaterEqual(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)>=Address(x.Arg2));
}
void LessEqual(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)<=Address(x.Arg2));
}
void Equal(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)==Address(x.Arg2));
}
void LogicalAnd(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)&&Address(x.Arg2));
}
void LogicalOr(Commend x){
	setMemory(x.Arg3,Address(x.Arg1)||Address(x.Arg2));
}
void ReadInt(Commend x){
	int Num;cin>>Num;
	setMemory(x.Arg1,Num);
}
void ReadChar(Commend x){
	char Char;cin>>Char;
	setMemory(x.Arg1,Char);
}
void WriteInt(Commend x){
	cout<<Address(x.Arg1);
}
void WriteChar(Commend x){
	putchar(Address(x.Arg1));
}
void Execute(){
	CmdFunction Cmd[]={
		NoOp/*Function*/,//1
		NoOp/*CallFunction*/,//2
		NoOp/*Undefined*/,//3
		Halt,//4
		NoOp,//5
		Set,//6
		NoOp/*Jump*/,//7
		NoOp/*JumpIf*/,//8
		NoOp/*Call*/,//9
		NoOp/*Return*/,//10
		Inverse,//11
		Add,//12
		Minus,//13
		Multiply,//14
		IntDivide,//15
		Modulo,//16
		LeftShift,//17
		RightShift,//18
		BitAnd,//19
		BitOr,//20
		BitXor,//21
		Greater,//22
		Less,//23
		GreaterEqual,//24
		LessEqual,//25
		Equal,//26
		LogicalAnd,//27
		LogicalOr,//28
		ReadInt,//29
		ReadChar,//30
		WriteInt,//31
		WriteChar//32
	};
	int i=1;
	for(;;){
		Ktx65.LINE=i;
		if(Token[i].opName==JMP){
			i=Ktx65.Line+Address(Token[i].Arg1);
			continue;
		}
		else if(Token[i].opName==JIF){
			if(Address(Token[i].Arg2))
				i=Ktx65.Line+Address(Token[i].Arg1);
			continue;
		}
		else if(Token[i].opName==CALL){
			Ktx65.sAddr1.push(Ktx65.Line);Ktx65.sAddr2.push(i+1);
			i=Address(Token[i].Arg1);
			continue;
		}
		else if(Token[i].opName==RET){
			if(Token[i].Arg1!="")setMemory("%ret",Address(Token[i].Arg1));
			Ktx65.Line=Ktx65.sAddr1.top(),i=Ktx65.sAddr2.top();
			Ktx65.sAddr1.pop(),Ktx65.sAddr2.pop();
			continue;
		}
		Cmd[Token[i].opName](Token[i]);
		i++;
	}
}
signed main(){
	int n;cin>>n;
	string line;
	for(int i=1;i<=n;i++){
		line="";
		while(line.size()==0||line[0]=='\r'||line[0]=='\n')getline(cin,line);
		Fixline(line);
		Code[i]=line.substr(0,line.size()-1);
	}
	Tokenizer(n);
	Execute();
	return 0;
}

```
