# Passo a Passo para Gerar o ControleEstoqueTEC.exe pelo GitHub

1. Crie um repositório no GitHub (ex: `controle-estoque-tec`).
2. Envie todos os arquivos do projeto para o repositório (`main`), garantindo que estejam incluídos:
   - `.github/workflows/build-exe.yml`
   - `python_server/` (`main.py`, `database.py`, `auth.py`, `paths.py`, `requirements.txt`, `TEC.spec`)
   - `windows_scripts/` (`*.bat`)
   - `server/seed_logsmart.json`
   - `src/`, `package.json`, `index.html`, `vite.config.ts`, `tsconfig.json`
   - `docs/`
3. No GitHub, clique na aba **Actions** -> **Build Controle de Estoque TEC (Windows x64 EXE)**.
4. O workflow roda automaticamente em máquina Windows 64-bit (`windows-latest`), compila o frontend (`npm run build`), empacota o servidor Python FastAPI + banco inicial via PyInstaller (`ControleEstoqueTEC.exe`) e gera o pacote completo.
5. Ao concluir (check verde), clique na execução e baixe o artefato **ControleEstoqueTEC-Windows-x64**.
6. *(Opcional)* Para criar uma página oficial de **Releases**, crie uma tag começando com `v` (ex: `git tag v1.0.0 && git push origin v1.0.0`).
