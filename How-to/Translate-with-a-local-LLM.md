# Translate the CSV files with a local LLM

Run a first machine translation of the strings that are still Japanese, using a local [Ollama](https://ollama.com/) server. This gives a draft to review by hand, not a final translation.

Input: `extracted_strings.csv` (from [`3_extract_from_pointer.py`](Scripts#3_extract_from_pointerpy)) and/or `output_all.csv` (from [`7_rtz_batch_extract.py`](Scripts#7_rtz_batch_extractpy)). Conventions to respect while reviewing: [Translation-conventions](Translation-conventions).

## 1. Start Ollama

The repository's `docker-compose.yaml` starts an `ollama/ollama` container named `ollama_gpu` on port `11434`, with all NVIDIA GPUs:

```sh
docker compose up -d
docker exec ollama_gpu ollama pull qwen2.5:7b
```

Check that it answers:

```sh
curl http://localhost:11434/api/tags
```

The script talks to `http://localhost:11434` and uses `qwen2.5:7b` by default. Any other model pulled in Ollama works with `--model`.

### On Windows

Install Docker directly in WSL rather than Docker Desktop, and install the CUDA toolkit for WSL ([cuda](https://developer.nvidia.com/cuda), [cuda wsl](https://developer.nvidia.com/cuda/wsl)). In WSL, give Docker access to the GPU:

```sh
# Add the NVIDIA repository
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
&& curl -s -L https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
&& curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Install the toolkit
sudo apt update
sudo apt install -y nvidia-container-toolkit

# Configure Docker
sudo nvidia-ctk runtime configure --runtime=docker

# Restart the Docker service in WSL
sudo service docker restart
```

## 2. Replace the card names

Card names must be identical in `code.bin` and in the `.rtz` files, so they come from a table (`name_table.json`) and not from the LLM. Apply it to both CSV files:

```powershell
python .\scripts\update_csv.py .\name_table.json .\extracted_strings.csv .\extracted_strings_updated.csv
python .\scripts\update_csv.py .\name_table.json .\output_all.csv .\output_all_updated.csv
```

## 3. Translate what is left

```powershell
python .\scripts\low_trad.py .\extracted_strings_updated.csv .\extracted_strings_updated_trad.csv
python .\scripts\low_trad.py .\output_all_updated.csv .\output_all_updated_trad.csv
```

Useful options: `--model`, `--limit N` (try on N lines first), `--dry-run` (count the lines to translate without calling Ollama), `--cache FILE`. All options: [Scripts](Scripts#low_tradpy).

The script:

- only translates rows that still contain Japanese, and drops the furigana (`<|kanji|kana|>` becomes the kanji);
- never sends the tokens listed in [Translation-conventions](Translation-conventions#placeholders-protected-by-the-scripts) to the model, it puts them back as they were;
- inserts a line break marker every 35 characters, without cutting words.

Keep in mind:

- **It resumes.** If the output file already exists, the script continues after the last row it contains. Delete the output file to start over.
- **It caches.** Translations are stored in `low_trad_cache.json` in the current folder, so an interrupted run loses nothing and identical strings are translated once. Delete the cache to force a new translation.
- The script writes `†` as the line break marker. That is right for `extracted_strings*.csv`. For `output_all*.csv` the reinjection expects `\n` (see [Extract-and-reinject-rtz-strings](Extract-and-reinject-rtz-strings#rules-for-the-translated-text)): check what the output contains before you inject it.

## 4. Review by hand

Open the `*_updated_trad.csv` files and fix the strings. These are the files read by the injection scripts (`4_inject_from_file.py` and `8_rtz_batch_inject.py`), see [Rebuild-the-ROM](Rebuild-the-ROM).

Also translate `furigana_inplace.csv` by hand: its `en` column is not filled by any script. See [Data-files](Data-files#furigana_inplace-csv) for the length limit.
