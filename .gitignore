#include <iostream>
#include <cstdlib>
#include <conio.h>
#define PROCESS_NUM 100
#define RECOURSE_NUM 100 using namespace std;
int Max[PROCESS_NUM][RECOURSE_NUM];
int Allocation[PROCESS_NUM][RECOURSE_NUM]; int Need[PROCESS_NUM][RECOURSE_NUM];
int Request[PROCESS_NUM][RECOURSE_NUM];
int Work[RECOURSE_NUM];
int Available[RECOURSE_NUM]; bool Finish[PROCESS_NUM];
int WaitFlag[PROCESS_NUM]; int Serial[PROCESS_NUM]; int n, m;
int num; int x, y;
bool CheckInput();
void CopyArray(int* A, int* B); void AddArray(int* A, int* B); bool CheckLess(int k);
bool CheckSafety(); void Init();
bool Input();
bool CheckRequest(); bool IsWait(int k); bool InputRequest();
void RefreshAAN(int k); void RollBack(int k); void DispResult();
void RefreshAvailable(); void DispWelcome(); void menu();

bool CheckInput(){ int i, j;
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
if(Need[i][j] + Allocation[i][j] != Max[i][j]){

x = i; y = j;
return false;
}
}
}
return true;
}

void CopyArray(int* A, int* B){ int i;
for(i = 0; i < m; i++){ A[i] = B[i];
}
}

void AddArray(int* A, int* B){ int i;
for(i = 0; i < m; i++){ A[i] = B[i] + A[i];
}
}

bool CheckLess(int k){ int i;
for(i = 0; i < m; i++){ if(Need[k][i] > Work[i]){
return false;
}
}
return true;
}
bool CheckSafety(){ int i;
int k = n;
CopyArray(Work, Available); for(i = 0; i < n; i++){
Finish[i] = false;
}
num = 0; while(k--){
for(i = 0; i < n; i++){
if(Finish[i] == false && CheckLess(i)){ AddArray(Work, Allocation[i]); Finish[i] = true;
Serial[num++] = i; break;
}
}

}
for(i = 0; i < n; i++){ if(Finish[i] == false){
return false;
}
}
return true;
}
void Init(){ int i, j;
for(i = 0; i < n; i++){ WaitFlag[i] = 0;
}
}
bool Input(){ int i, j; Init();
cout << "Please input number of process N and number of types of resources M:\n"; cout << "N = ";
cin >> n;
cout << "M = "; cin >> m;
cout << endl;
for(i = 0; i < m; i++){
cout << "Please input the Available resources of type " << i + 1 << ": "; cin >> Available[i];
}
cout << endl;
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
cout << "Please input the Max resources of type " << j + 1 << " for process "
<< i + 1 << ": ";
cin >> Max[i][j];
}
cout << endl;
}
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
cout << "Please input the Allocation resources of type " << j + 1 << " for process " << i + 1 << ": ";
cin >> Allocation[i][j];
cout << "Please input the Need resources of type " << j + 1 << " for process "
<< i + 1 << ": ";
cin >> Need[i][j]; cout << endl;
}
}
return CheckInput();
}
bool CheckRequest(){

int i, j;
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
if(Request[i][j] > Need[i][j]){ x = i;
y = j;
return false;
}
}

}
return true;
}
bool IsWait(int k){ int j;
for(j = 0; j < m; j++){ if(Request[k][j] > Available[j]){
return true;
}
}
return false;
}
bool InputRequest(){ int i, j;
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
cout << "Process " << i + 1 << " resources " << j + 1 << ": "; cin >> Request[i][j];
}
cout << endl;
}
return CheckRequest();
}
void RefreshAAN(int k){ int j;
for(j = 0; j < m; j++){
Available[j] = Available[j] - Request[k][j]; Allocation[k][j] = Allocation[k][j] + Request[k][j]; Need[k][j] = Need[k][j] - Request[k][j];
}
}
void RollBack(int k){ int j;
for(j = 0; j < m; j++){
Available[j] = Available[j] + Request[k][j]; Allocation[k][j] = Allocation[k][j] - Request[k][j]; Need[k][j] = Need[k][j] + Request[k][j];
}
}
void DispResult(){

int i, j;
cout << "\n\nDistribution status:\n";
cout << "	\n";
for(i = 0; i < n; i++){ if(WaitFlag[i] == 0){
cout << "Process " << i + 1 << " distribution succeeded!" << endl;
}
else{
cout << "Process " << i + 1 << " distribution failed! Waiting..." << endl;
}
}
cout << "\n\n";
for(j = 0; j < m; j++){
cout << "Recourse " << j + 1 << " available: " << Allocation[j] << endl;
}
cout << "\n\n";
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
cout << "Process " << i + 1 << " allocate resources " << j + 1 << " is: " << Allocation[i][j] << endl;
}
}
cout << "	\n\n";
cout << "Press Enter to continue...";
}
void RefreshAvailable(){ int i, j;
for(i = 0; i < n; i++){ for(j = 0; j < m; j++){
Available[j] = Available[j] - Allocation[i][j];
}
}
}
void DispWelcome(){ cout << "\n\n";
cout << "\t\t**************************************************\n"; cout << "\t\t\t\t\tBanker Algorithm\n";
cout << "\t\t**************************************************\n\n\n"; cout << "\t\tName: KAZIM ALI\n";
cout << "\t\tID Number: 24170956\n\n\n"; cout << "Press any key to continue..."; getch();
system("cls");
}
void menu(){
cout << "\t\t**************************************************\n"; cout << "\t\t\t\t\tBanker Algorithm\n";
cout << "\t\t**************************************************\n\n\n"; cout << "\t\tPress 1 - Continue request for distribution\n";
cout << "\t\tPress 2 - Re input every kind of processes and resources, then be

distributed\n";
cout << "\t\tPress 0 - Exit\n";
cout << "\t\tPlease select the operation: ";
}
int main(){ int i, j;
int flag = 1; DispWelcome(); while(flag){
f: cout << "--------------------Start Basic Input	\n\n";
while(Input() == false){
cout << "Error(s): incorrect data, please re input the data\n";
cout << "Info: the resources " << y + 1 << " of process " << x + 1 << " is incorrect! Please check if (Allocation + Need = Max)\n\n";
}
cout << "	Basic Input End	\n\n"; RefreshAvailable();
e: cout << "-------------------Start Request Input	\n\n";
while(InputRequest() == false){
cout << "\nError(s): the number of requested resources input is larger than needed resources, please re input the number\n";
cout << "Info: The resources" << y + 1 << " for process " << x + 1 << " is error.\nPlease check again!\n\n";
}
cout << "--------------------Request Input End	\n\n";
for(i = 0; i < n; i++){ if(IsWait(i)){
WaitFlag[i] = 1;
cout << "Because of process " << i + 1 << " is lake of resource; therefore distribution fail, need to wait	\n";
}
else{
RefreshAAN(i); if(CheckSafety()){
WaitFlag[i] = 0;
cout << "Process " << i + 1 << " passed Safety Check, distribution succeed!\nSafety serial number is:\n";
for(int k = 0; k < num; k++){
cout << (k ? "-->" : "") << Serial[k] + 1;
}
cout << "\n\n";
}
else{
WaitFlag[i] = 1; RollBack(i);
cout << "Process " << i + 1 << " did not pass Safety Check, distribution fail, need to wait...\n";
}
}
}

DispResult(); getch(); system("cls"); menu();
char c; cin >> c;
switch(c){
case '1': system("cls"); goto e; break; case '2': system("cls"); goto f; break; case '0': flag = 0; break;
}
}
}

