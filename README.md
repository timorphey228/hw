# Snakemake Python Workflow  
  
## Описание  
Простой Snakemake workflow, который запускает Python скрипт и сохраняет вывод в файл.  
  
## Структура проекта  
\`\`\`  
hw/  
├── hello.py          # Python скрипт  
├── Snakefile         # Snakemake workflow  
├── output.txt        # Результат (создается автоматически)  
└── README.md         # Эта инструкция  
\`\`\`  
  
## Как запустить  
1. **Активируйте окружение Snakemake:**  
\`\`\`bash  
conda activate snakemake-env  
\`\`\`  
  
2. **Запустите workflow:**  
\`\`\`bash  
snakemake --cores 1  
\`\`\`  
  
3. **Проверьте результат:**  
\`\`\`bash  
type output.txt  
\`\`\`  
  
## Ожидаемый результат  
После выполнения команды \`snakemake --cores 1\`:  
  
1. В терминале увидите:  
\`\`\`  
2 of 2 steps (100%) done  
\`\`\`  
  
2. Файл \`output.txt\` будет содержать:  
\`\`\`  
hello world  
\`\`\`  
  
## Проверка задания  
Если при запуске \`type output.txt\` вы видите \`hello world\` - задание выполнено успешно.  
  
---  
*Инструкция проверена на Windows 10/11 с Snakemake 7.x* 
