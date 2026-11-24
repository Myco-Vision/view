<template>
  <div class="flex flex-col gap-[18px] min-h-full">

    <!-- Welcome Header & Quota Badge -->
    <ClientOnly>
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <h1 class="text-xl sm:text-[22px] font-normal text-slate-100">Welcome, <strong class="font-bold text-white">{{ firstName }}!</strong></h1>

        <!-- Scan Quota Badge -->
        <div class="flex items-center gap-2">
          <div v-if="isSubscribed" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 text-xs font-bold">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
            <span>Unlimited Scans (PRO)</span>
          </div>
          <div v-else class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full border text-xs font-semibold"
            :class="remainingScans === 0 ? 'bg-red-950/60 border-red-500/40 text-red-300' : 'bg-emerald-950/60 border-emerald-800/50 text-emerald-300'"
          >
            <span>Free Tier: <strong class="text-white">{{ remainingScans !== null ? remainingScans : 3 }} / 3</strong> scans left</span>
            <NuxtLink to="/users/subscription" class="text-xs font-bold text-emerald-400 hover:text-emerald-300 underline ml-0.5">
              Upgrade
            </NuxtLink>
          </div>
        </div>
      </div>
    </ClientOnly>

    <!-- Quota exhausted callout -->
    <ClientOnly>
      <div v-if="!canScan && !isSubscribed" class="p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-xs flex flex-col gap-2">
        <div class="flex items-start gap-2">
          <AppIcon name="warning" class="w-4 h-4 text-amber-600 mt-0.5 shrink-0" />
          <div>
            <p class="font-bold">Free Scan Limit Reached (3 of 3 used)</p>
            <p class="text-[11.5px] mt-0.5 text-amber-800 leading-relaxed">
              You've used all 3 free scans. All your saved scans remain permanently accessible! Subscribe for only ₱149/mo to continue identifying mushrooms.
            </p>
          </div>
        </div>
        <NuxtLink to="/users/subscription" class="self-start py-1.5 px-3 rounded-lg bg-emerald-600 text-white font-bold text-xs hover:bg-emerald-700 transition no-underline">
          Upgrade to Premium →
        </NuxtLink>
      </div>
    </ClientOnly>

    <!-- Two-column card -->
    <div class="grid grid-cols-1 lg:grid-cols-2 bg-white border border-[#e2e8f0] rounded-[14px] overflow-hidden shadow-sm">

      <!-- ── LEFT: Bento scan area ─────────────────────── -->
      <div class="p-4 sm:p-6 flex flex-col gap-3 border-b lg:border-b-0 lg:border-r border-[#e2e8f0]">
        <div class="text-center">
          <h2 class="text-[15px] font-semibold text-[#0f172a]">Scan Mushroom</h2>
          <p class="text-[12px] text-[#64748b] mt-0.5">
            For best results, capture the mushroom in a bright, well-lit area with no objects blocking it.
          </p>
        </div>

        <!-- Scan Result tile (shows preview once an image is chosen) -->
        <div class="flex-1 min-h-[220px] sm:min-h-[260px] relative rounded-[20px] border border-[#b0cfb0] bg-[#f8fbf3] overflow-hidden flex items-center justify-center">
          <div v-if="!previewUrl" class="flex flex-col items-center justify-center gap-2 p-6 text-center">
            <svg class="w-[64px] h-[64px] text-[#b0cfb0]" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                 stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
              <circle cx="16.5" cy="7.5" r="1.5" fill="currentColor"/>
              <path d="M3 17l5.5-6.5 4 4.5 3-3.5L21 17" fill="currentColor" fill-opacity="0.35"/>
            </svg>
            <h3 class="text-[17px] font-semibold text-[#334155] mt-1">Scan Result</h3>
            <p class="text-[12.5px] text-[#64748b]">Your image result will appear here</p>
          </div>
          <template v-else>
            <img :src="previewUrl" alt="Mushroom preview" class="absolute inset-0 w-full h-full object-cover" @error="onPreviewError" />
            <button class="absolute top-2.5 right-2.5 bg-black/50 text-white border-none rounded-md py-[3px] px-2.5 text-[12px] cursor-pointer font-sans" @click="clearImage">✕ Remove</button>
          </template>
        </div>

        <!-- Instructional Microcopy Prompt -->
        <div class="flex items-start gap-2.5 px-3.5 py-2.5 rounded-xl bg-[#f0fdf4] border border-[#bbf7d0] text-[#166534]">
          <svg class="w-4 h-4 text-[#059669] mt-0.5 shrink-0" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="10"/>
            <line x1="12" y1="16" x2="12" y2="12"/>
            <line x1="12" y1="8" x2="12.01" y2="8"/>
          </svg>
          <p class="text-[11.5px] leading-relaxed">
            <strong class="font-semibold">Scanning Tip:</strong> Capture the mushroom in a <strong class="font-semibold">bright, well-lit place</strong> and make sure <strong class="font-semibold">no hands, leaves, or other objects are blocking it</strong> so the AI can clearly see its cap and stem.
          </p>
        </div>

        <!-- Capture + Upload tiles -->
        <div class="grid grid-cols-2 gap-3">
          <!-- Capture Image -->
          <button
            class="flex flex-col items-center justify-center gap-1.5 py-6 px-3 rounded-[18px] border-none bg-[#d5f3e2] hover:bg-[#c3ecd4] cursor-pointer transition-all duration-[0.18s] hover:-translate-y-0.5 hover:shadow-md font-sans text-center"
            @click="openCamera"
          >
            <svg class="w-[40px] h-[40px] text-[#059669]" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                 stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/>
              <circle cx="12" cy="13" r="4"/>
            </svg>
            <span class="text-[14px] font-bold text-[#047857] mt-0.5">Capture Image</span>
            <span class="text-[11.5px] text-[#4b7a66]">Take a photo of the mushroom</span>
          </button>

          <!-- Upload Image -->
          <label
            class="relative flex flex-col items-center justify-center gap-1.5 py-6 px-3 rounded-[18px] bg-[#e4efd6] hover:bg-[#d8e8c6] cursor-pointer transition-all duration-[0.18s] hover:-translate-y-0.5 hover:shadow-md font-sans text-center"
            :class="{ 'bg-[#d8e8c6] ring-2 ring-[#10b981]': isDragging }"
            @dragover.prevent="isDragging = true"
            @dragleave="isDragging = false"
            @drop.prevent="handleDrop"
          >
            <input
              ref="fileInput"
              type="file"
              accept="image/jpeg,image/jpg,image/png,image/webp"
              class="absolute w-[1px] h-[1px] overflow-hidden [clip:rect(0,0,0,0)]"
              @change="handleFileChange"
            />
            <svg class="w-[40px] h-[40px] text-[#5c7a52]" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                 stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M18 10h-1.26A8 8 0 1 0 9 20h9a5 5 0 0 0 0-10z"/>
              <polyline points="12 12 12 17"/>
              <polyline points="9.5 14.5 12 12 14.5 14.5"/>
            </svg>
            <span class="text-[14px] font-bold text-[#4d6a3f] mt-0.5">Upload Image</span>
            <span class="text-[11.5px] text-[#6b8560]">Select a photo from your device</span>
          </label>
        </div>

        <!-- Specimen Already Unlocked in MycoDex Notice -->
        <div v-if="duplicateErrorType === 'specimen_unlocked'" class="p-3.5 rounded-xl border border-amber-300 bg-amber-50 flex flex-col gap-2 text-left">
          <div class="flex items-center gap-2">
            <span class="w-6 h-6 rounded-full bg-amber-200 text-amber-800 flex items-center justify-center shrink-0">
              <AppIcon name="lock" class="w-3.5 h-3.5" />
            </span>
            <span class="text-[13px] font-bold text-amber-900">Specimen Already Unlocked</span>
          </div>
          <p class="text-[12px] text-amber-800 leading-relaxed">
            You have already discovered and unlocked <strong>{{ duplicateSpeciesName || 'this specimen' }}</strong> in your MycoDex. Repeat scans of the same specimen are disabled to prevent duplicate reward points.
          </p>
          <NuxtLink
            to="/mycodex?tab=unlocked"
            class="self-start py-1.5 px-3 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11.5px] font-bold no-underline inline-flex items-center gap-1.5 transition-colors shadow-xs"
          >
            <span>View in MycoDex (Unlocked Tab)</span>
            <span>→</span>
          </NuxtLink>
        </div>

        <!-- Duplicate Image Upload Notice -->
        <div v-else-if="duplicateErrorType === 'duplicate_image'" class="p-3.5 rounded-xl border border-red-300 bg-red-50 flex flex-col gap-1.5 text-left">
          <div class="flex items-center gap-2">
            <span class="w-6 h-6 rounded-full bg-red-200 text-red-800 flex items-center justify-center shrink-0">
              <AppIcon name="camera" class="w-3.5 h-3.5" />
            </span>
            <span class="text-[13px] font-bold text-red-900">Duplicate Image Detected</span>
          </div>
          <p class="text-[12px] text-red-800 leading-relaxed">
            {{ uploadError || 'This exact mushroom photo has already been scanned. Duplicate scans of the same image are not permitted.' }}
          </p>
        </div>

        <!-- Standard error message -->
        <p v-else-if="uploadError" class="text-[12.5px] text-red-600 text-center">{{ uploadError }}</p>

        <!-- Upload button -->
        <button class="flex items-center justify-center gap-2 p-[13px] rounded-[10px] bg-[#7a956a] text-white border-none text-[14px] font-semibold font-sans cursor-pointer transition-colors duration-[0.18s] disabled:opacity-55 disabled:cursor-not-allowed hover:not-disabled:bg-[#5c7a52]" @click="analyzeImage" :disabled="isAnalyzing || !selectedFile">
          <span v-if="isAnalyzing" class="w-[15px] h-[15px] border-2 border-white/35 border-t-white rounded-full animate-spin" />
          {{ isAnalyzing ? 'Analyzing…' : 'Upload picture' }}
        </button>
      </div>

      <!-- ── RIGHT: Result Panel ───────── -->
      <div v-if="result" class="p-4 sm:p-6 flex flex-col gap-3 overflow-y-auto">

        <!-- Unified Rewards & MycoDex Banner -->
        <div v-if="(scanReward && scanReward.points_earned > 0) || (mycodexReward && mycodexReward.eligible)" class="p-3.5 rounded-xl border border-emerald-200 bg-gradient-to-r from-emerald-50 via-teal-50 to-green-50 flex flex-col gap-2">
          <div class="flex items-center justify-between gap-2">
            <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-bold text-emerald-800 bg-emerald-200/60 border border-emerald-300">
              <AppIcon name="sparkles" class="w-3.5 h-3.5 text-emerald-600" />
              <span>{{ (scanReward?.is_new_discovery || mycodexReward?.is_new_species) ? 'New Specimen Unlocked!' : 'Contribution Recorded!' }}</span>
            </span>
            <span v-if="scanReward && scanReward.points_earned > 0" class="text-xs font-extrabold text-emerald-700 bg-white/90 px-2 py-0.5 rounded-md border border-emerald-200 shadow-2xs">
              +{{ scanReward.points_earned }} Wallet Pts
            </span>
          </div>
          <div class="text-[12px] text-slate-700 flex flex-col gap-0.5">
            <p class="font-medium flex flex-wrap items-center gap-1.5">
              <span v-if="scanReward?.discovery_bounty" class="text-emerald-800 font-bold">🎯 Discovery Bounty (+{{ scanReward.discovery_bounty }} pts)</span>
              <span v-if="scanReward?.has_location" class="text-sky-700 font-semibold">📍 Geotag Bonus (+3 pts)</span>
              <span class="text-slate-600">🌿 Consented Scan (+5 pts)</span>
            </p>
            <p class="text-[11px] text-emerald-800 font-medium">
              Added to your Spendable Reward Wallet. Current balance: <strong>{{ scanReward?.new_balance }} pts</strong> (Redeemable for 7-Day Pro Passes or discounts).
            </p>
          </div>
        </div>

        <!-- Info card -->
        <div class="py-3.5 px-4 border border-[#e2e8f0] rounded-xl bg-[#fafdfa] flex flex-col gap-1.5">
          <div class="flex items-center gap-2 text-[13px]">
            <span class="text-[#64748b] min-w-[120px] text-right">Mushroom name:</span>
            <span class="text-[#0f172a] font-bold">{{ result.name }}</span>
          </div>
          <div class="flex items-center gap-2 text-[13px]">
            <span class="text-[#64748b] min-w-[120px] text-right">Classification:</span>
            <span
              class="font-bold flex items-center gap-1.5 py-[3px] px-2.5 rounded-[20px]"
              :class="{
                'text-[#166534] bg-[#dcfce7]': result.classification === 'Edible',
                'text-[#991b1b] bg-[#fee2e2]': result.classification === 'Poisonous',
                'text-[#92400e] bg-[#fef3c7]': result.classification !== 'Edible' && result.classification !== 'Poisonous'
              }"
            >
              {{ result.classification }}
              <svg v-if="result.classification === 'Edible'" class="w-4 h-4 shrink-0" xmlns="http://www.w3.org/2000/svg"
                   viewBox="0 0 24 24" fill="currentColor">
                <circle cx="12" cy="12" r="12" fill="#22c55e"/>
                <path d="M7 12.5l3.5 3.5 6.5-7" stroke="#fff"
                      stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
              </svg>
              <svg v-else-if="result.classification === 'Poisonous'" class="w-4 h-4 shrink-0" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
                <circle cx="12" cy="12" r="12" fill="#ef4444"/>
                <path d="M15 9l-6 6M9 9l6 6" stroke="#fff" stroke-width="2" stroke-linecap="round"/>
              </svg>
              <svg v-else class="w-4 h-4 shrink-0" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none">
                <circle cx="12" cy="12" r="12" fill="#f59e0b"/>
                <path d="M12 8v4m0 4h.01" stroke="#fff" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </span>
          </div>
          <div class="flex items-center gap-2 text-[13px]">
            <span class="text-[#64748b] min-w-[120px] text-right">Confidence level:</span>
            <span class="text-[#0f172a] font-bold">{{ result.confidence }}%</span>
          </div>
        </div>

        <!-- Divider -->
        <hr class="border-0 border-t border-[#e2e8f0] m-0" />

        <!-- Brief info -->
        <div class="flex flex-col gap-1.5">
          <p class="text-[13px] font-medium text-[#0f172a]">Brief information:</p>
          <p class="text-[12.5px] text-[#0f172a] leading-[1.65] text-justify">
            <em class="italic underline font-semibold">{{ result.name }}</em>{{ result.descriptionRest }}
          </p>
          <p v-if="result.habitat" class="text-[12px] text-[#334155] leading-[1.5]">
            <strong class="text-[#0f172a]">Habitat:</strong> {{ result.habitat }}
          </p>
          <a :href="result.reference" target="_blank" rel="noopener noreferrer" class="text-[11px] text-[#64748b] break-all no-underline leading-normal hover:underline">{{ result.reference }}</a>
        </div>

        <!-- Map (dynamic based on GPS or manually entered coordinates) -->
        <div class="flex-1 flex flex-col gap-2 min-h-0">
          <div class="flex items-start justify-between gap-2">
            <p class="text-[13px] font-medium text-[#0f172a]">Pin mushroom location</p>
            <div class="flex items-center gap-2">
              <span v-if="locationMode === 'gps' && geoError" class="text-[11px] text-[#ef4444] flex items-center gap-1.5">
                {{ geoError }}
                <button @click="fetchUserLocation" class="text-[11px] font-semibold text-[#059669] hover:underline cursor-pointer bg-transparent border-none p-0">Retry</button>
              </span>
              <span v-else-if="isLocating" class="text-[11px] text-[#64748b] flex items-center gap-1">
                <span class="w-[10px] h-[10px] border-[1.5px] border-[#64748b]/30 border-t-[#64748b] rounded-full animate-spin" />
                Getting location…
              </span>
              <span v-else-if="userLat !== null" class="text-[11px] text-[#64748b] text-right">
                <span v-if="isResolvingName" class="text-[10px] text-[#94a3b8] block">Looking up place name…</span>
                <span v-else-if="locationName" class="font-semibold text-[#0f172a] inline-flex items-center justify-end gap-1"><AppIcon name="map-pin" class="w-3 h-3 text-[#059669]" />{{ locationName }}</span>
                <span :class="locationName ? 'text-[10px] text-[#94a3b8]' : ''" class="inline-flex items-center justify-end gap-1"><AppIcon name="map-pin" class="w-3 h-3 text-[#64748b]" />{{ userLat.toFixed(5) }}, {{ userLng!.toFixed(5) }}</span>
              </span>
            </div>
          </div>

          <!-- Location source toggle -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-1 p-1 rounded-[10px] bg-[#f1f5f9] border border-[#e2e8f0]">
            <button
              type="button"
              class="w-full py-2 px-2.5 rounded-lg text-[12px] font-semibold border-none cursor-pointer transition-colors inline-flex items-center justify-center gap-1.5 whitespace-nowrap"
              :class="locationMode === 'gps' ? 'bg-white text-[#059669] shadow-sm' : 'bg-transparent text-[#64748b] hover:text-[#0f172a]'"
              @click="fetchUserLocation"
            >
              <AppIcon name="radar" class="w-3.5 h-3.5" /><span>Use my current location</span>
            </button>
            <button
              type="button"
              class="w-full py-2 px-2.5 rounded-lg text-[12px] font-semibold border-none cursor-pointer transition-colors inline-flex items-center justify-center gap-1.5 whitespace-nowrap"
              :class="locationMode === 'manual' ? 'bg-white text-[#059669] shadow-sm' : 'bg-transparent text-[#64748b] hover:text-[#0f172a]'"
              @click="selectManualMode"
            >
              <AppIcon name="pencil" class="w-3.5 h-3.5" /><span>Enter coordinates</span>
            </button>
          </div>

          <!-- Manual coordinates form -->
          <div v-if="locationMode === 'manual'" class="flex flex-col gap-1.5 p-2.5 rounded-[10px] bg-[#f0fdf4] border border-[#bbf7d0]">
            <p class="text-[11.5px] text-[#166534] leading-snug">
              Picked it somewhere without signal? Enter the exact spot where you found the mushroom.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-[1fr_1fr_auto] gap-2">
              <input
                v-model="manualLat"
                type="text"
                inputmode="decimal"
                placeholder="Latitude e.g. 14.5995"
                aria-label="Latitude"
                class="w-full py-2 px-3 rounded-lg border border-[#d1d5db] bg-white text-[12.5px] text-[#0f172a] placeholder:text-[#94a3b8] focus:outline-none focus:border-[#10b981] focus:ring-2 focus:ring-[#10b981]/20"
                @paste="onCoordPaste"
                @keyup.enter="applyManualCoordinates"
              />
              <input
                v-model="manualLng"
                type="text"
                inputmode="decimal"
                placeholder="Longitude e.g. 120.9842"
                aria-label="Longitude"
                class="w-full py-2 px-3 rounded-lg border border-[#d1d5db] bg-white text-[12.5px] text-[#0f172a] placeholder:text-[#94a3b8] focus:outline-none focus:border-[#10b981] focus:ring-2 focus:ring-[#10b981]/20"
                @keyup.enter="applyManualCoordinates"
              />
              <button
                type="button"
                class="py-2 px-4 rounded-lg bg-[#059669] hover:bg-[#047857] text-white text-[12.5px] font-semibold border-none cursor-pointer transition-colors"
                @click="applyManualCoordinates"
              >
                Pin on map
              </button>
            </div>
            <p v-if="manualError" class="text-[11px] text-[#ef4444]">{{ manualError }}</p>
            <p v-else class="text-[10.5px] text-[#64748b] leading-snug">
              Decimal degrees (14.5995) or degrees-minutes-seconds (14°35'58"N) both work. You can paste "lat, lng" from Google Maps or your phone's GPS app into the first box. Use negative values for South/West.
            </p>
          </div>

          <div class="w-full h-[240px] sm:h-[280px] rounded-[10px] overflow-hidden border border-[#e2e8f0] shrink-0">
            <iframe
              title="Mushroom location"
              :src="mapEmbedUrl"
              class="w-full h-full block border-0"
              loading="lazy"
            />
          </div>
          <button
            class="self-center flex items-center gap-1.5 bg-transparent border-none font-sans text-[13.5px] font-semibold cursor-pointer underline py-0.5 transition-colors duration-[0.18s] disabled:opacity-50 disabled:cursor-not-allowed"
            :class="locationSaved ? 'text-[#059669]' : 'text-[#0f172a] hover:text-[#059669]'"
            :disabled="isSavingLocation || userLat === null"
            @click="saveLocation"
          >
            <span v-if="isSavingLocation" class="w-[12px] h-[12px] border-[1.5px] border-[#0f172a]/30 border-t-[#0f172a] rounded-full animate-spin" />
            {{ locationSaved ? '✓ Location saved' : 'Save location' }}
          </button>
        </div>

      </div>

      <!-- Empty state when no result -->
      <div v-else class="hidden lg:flex items-center justify-center bg-[#f8fafc] p-6 lg:col-start-2">
        <div class="text-center max-w-[260px] flex flex-col items-center gap-3">
          <AppIcon name="mushroom" class="w-14 h-14 text-[#94a3b8] opacity-60" />
          <h3 class="text-[18px] font-semibold text-[#475569]">Ready to Analyze</h3>
          <p class="text-[13.5px] text-[#64748b] leading-[1.5]">Upload a mushroom picture on the left to see the AI classification and confidence results here.</p>
        </div>
      </div>
    </div>

    <!-- ── FULLSCREEN CAMERA OVERLAY & MODALS ─────────────── -->
    <ClientOnly>
      <Teleport to="body">
      <div v-if="isCameraOpen" class="fixed inset-0 z-[55] bg-black">
        <video
          ref="videoRef"
          autoplay
          playsinline
          muted
          class="absolute inset-0 w-full h-full object-cover bg-[#111]"
          @loadeddata="scheduleAutoScan(150)"
        ></video>

        <!-- Top camera instructional prompt -->
        <div class="absolute top-5 left-0 right-0 flex justify-center px-4 pointer-events-none">
          <div class="px-4 py-2 rounded-xl bg-black/65 backdrop-blur-sm border border-white/15 text-white text-[12px] text-center max-w-sm leading-snug shadow-md">
            Capture the mushroom in a <strong class="text-emerald-300">bright place</strong> without any objects blocking it.
          </div>
        </div>

        <!-- Status pill -->
        <div v-if="scanStatus" class="absolute left-0 right-0 bottom-[120px] flex justify-center px-4 pointer-events-none">
          <span
            class="px-4 py-2 rounded-full text-[13px] font-medium text-white backdrop-blur-sm text-center shadow-sm transition-colors"
            :class="{
              'bg-emerald-600/90': cameraDetectionState === 'mushroom',
              'bg-red-600/85': scanStatusType === 'error' || cameraDetectionState === 'not_mushroom',
              'bg-black/65': scanStatusType !== 'error' && cameraDetectionState !== 'mushroom' && cameraDetectionState !== 'not_mushroom',
            }"
          >{{ scanStatus }}</span>
        </div>

        <!-- Bottom bar: Cancel | Shutter | spacer -->
        <div class="absolute bottom-0 left-0 right-0 min-h-[100px] pb-[env(safe-area-inset-bottom)] bg-black/60 flex items-center justify-between px-5 backdrop-blur-[5px]">
          <button
            class="bg-transparent border-none text-white cursor-pointer text-[14px] font-medium font-sans w-[60px] text-left"
            :disabled="isCapturing"
            @click="closeCamera"
          >Cancel</button>

          <!-- Shutter (enabled automatically once auto-scan identifies a mushroom) -->
          <button
            class="w-[68px] h-[68px] rounded-full border-4 flex items-center justify-center cursor-pointer transition active:scale-95 disabled:opacity-40 disabled:cursor-not-allowed"
            :class="cameraDetectionState === 'mushroom' && !isCapturing
              ? 'border-emerald-400 bg-emerald-400/25 shadow-[0_0_0_4px_rgba(16,185,129,0.2)]'
              : 'border-white/70 bg-white/15'"
            :disabled="isCapturing || cameraDetectionState !== 'mushroom'"
            :title="cameraDetectionState === 'mushroom' ? 'Capture mushroom photo' : 'Point camera at a mushroom to enable capture'"
            aria-label="Capture"
            @click="captureAndAnalyze"
          >
            <span v-if="isCapturing" class="w-6 h-6 border-2 border-white/40 border-t-white rounded-full animate-spin" />
            <span v-else class="w-[52px] h-[52px] rounded-full bg-white" />
          </button>

          <div class="w-[60px]"></div> <!-- Spacer keeps shutter centered -->
        </div>
      </div>
    </Teleport>

    <!-- ── UPGRADE TO PREMIUM MODAL ───────────────────────── -->
    <Teleport to="body">
      <div v-if="showUpgradeModal" class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-xs p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-200 flex flex-col gap-4 relative animate-in fade-in zoom-in duration-200">
          <button @click="showUpgradeModal = false" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 text-sm p-1 cursor-pointer bg-transparent border-none">
            ✕
          </button>

          <div class="w-12 h-12 rounded-2xl bg-emerald-500/10 text-emerald-600 flex items-center justify-center">
            <svg class="w-6 h-6" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
            </svg>
          </div>

          <div>
            <h3 class="text-lg font-bold text-slate-900">Free Scan Limit Reached (3 of 3 used)</h3>
            <p class="text-xs text-slate-500 mt-1 leading-relaxed">
              You've completed your <strong>3 free lifetime scans</strong>. All your saved scans, collections, and history remain permanently safe! To continue identifying wild mushrooms, upgrade to MycoVision Premium.
            </p>
          </div>

          <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex flex-col gap-2.5 text-xs text-slate-700">
            <div class="flex items-center justify-between font-bold">
              <span class="inline-flex items-center gap-1.5"><AppIcon name="sparkles" class="w-4 h-4 text-emerald-600" />Premium Monthly</span>
              <span class="text-emerald-700 font-extrabold text-sm">₱149 / month</span>
            </div>
            <div class="flex items-center justify-between font-bold">
              <span class="inline-flex items-center gap-1.5"><AppIcon name="star" class="w-4 h-4 text-amber-500" />Premium Annual <span class="text-[10px] bg-emerald-100 text-emerald-800 px-1.5 py-0.5 rounded">Save ~27%</span></span>
              <span class="text-emerald-700 font-extrabold text-sm">₱1,299 / year</span>
            </div>
            <div class="pt-1 border-t border-slate-200/60 text-[11px] text-slate-500 flex items-center gap-2">
              <span class="font-medium text-slate-700">Supported Payments:</span>
              <span class="font-semibold text-slate-600">GCash • Maya • Cards • GrabPay</span>
            </div>
          </div>

          <div class="flex flex-col-reverse sm:flex-row sm:items-center sm:justify-end gap-2.5 pt-2">
            <button @click="showUpgradeModal = false" class="w-full sm:w-auto px-4 py-2.5 rounded-xl border border-slate-200 bg-white text-xs font-semibold text-slate-600 hover:bg-slate-50 cursor-pointer text-center">
              Maybe Later
            </button>
            <NuxtLink to="/users/subscription" @click="showUpgradeModal = false" class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold hover:bg-emerald-700 transition no-underline shadow-sm text-center">
              View Plans &amp; Subscribe →
            </NuxtLink>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- ── DATA CONSENT MODAL (shows once after first scan) ── -->
    <Teleport to="body">
      <Transition
        enter-active-class="transition duration-300 ease-out"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div v-if="showConsentModal" class="fixed inset-0 z-[60] flex items-center justify-center bg-black/65 backdrop-blur-sm p-4">
          <Transition
            enter-active-class="transition duration-300 ease-out"
            enter-from-class="opacity-0 scale-95 translate-y-2"
            enter-to-class="opacity-100 scale-100 translate-y-0"
          >
            <div v-if="showConsentModal" class="bg-white rounded-2xl max-w-[440px] w-full shadow-2xl border border-slate-200 overflow-hidden">

              <!-- Gradient header -->
              <div class="bg-gradient-to-br from-[#10b981] to-[#059669] p-6 flex flex-col items-center gap-3 text-center">
                <div class="w-16 h-16 rounded-2xl bg-white/20 backdrop-blur-sm flex items-center justify-center text-white">
                  <AppIcon name="brain" class="w-9 h-9" />
                </div>
                <div>
                  <h3 class="text-[18px] font-bold text-white">Help Train Our AI</h3>
                  <p class="text-[13px] text-emerald-100 mt-1">Make MycoVision smarter for everyone</p>
                </div>
              </div>

              <!-- Body -->
              <div class="p-6 flex flex-col gap-4">
                <p class="text-[13.5px] text-[#334155] leading-relaxed">
                  You just completed your first scan!
                  <br><br>
                  Would you like to <strong class="text-[#0f172a]">contribute your scan data</strong> to help improve the mushroom identification AI?
                  Your images and classification results may be used to retrain the model and make it more accurate for all foragers.
                </p>

                <!-- What's shared bullets -->
                <div class="bg-[#f8fafc] border border-[#e2e8f0] rounded-xl p-4 flex flex-col gap-2.5">
                  <p class="text-[12px] font-bold text-[#64748b] uppercase tracking-wide">What would be shared:</p>
                  <div class="flex items-start gap-2.5 text-[13px] text-[#334155]">
                    <span class="text-[#10b981] mt-0.5 shrink-0">✓</span>
                    <span>Your mushroom scan <strong>images</strong></span>
                  </div>
                  <div class="flex items-start gap-2.5 text-[13px] text-[#334155]">
                    <span class="text-[#10b981] mt-0.5 shrink-0">✓</span>
                    <span>AI classification result (edible / poisonous)</span>
                  </div>
                  <div class="flex items-start gap-2.5 text-[13px] text-[#334155]">
                    <span class="text-[#ef4444] mt-0.5 shrink-0">✗</span>
                    <span class="text-[#64748b]">Your personal information is <strong class="text-[#0f172a]">never</strong> shared</span>
                  </div>
                </div>

                <p class="text-[11.5px] text-[#94a3b8] text-center">
                  You can change this preference anytime in your account settings.
                </p>
              </div>

              <!-- Actions -->
              <div class="px-6 pb-6 flex flex-col-reverse sm:flex-row gap-2.5 sm:gap-3">
                <button
                  id="btn-consent-decline"
                  :disabled="isSubmittingConsent"
                  class="w-full sm:flex-1 py-2.5 rounded-xl border border-[#e2e8f0] bg-white text-[13.5px] font-semibold text-[#64748b] hover:bg-[#f8fafc] transition cursor-pointer disabled:opacity-50"
                  @click="submitConsent(false)"
                >
                  No thanks
                </button>
                <button
                  id="btn-consent-allow"
                  :disabled="isSubmittingConsent"
                  class="w-full sm:flex-1 py-2.5 rounded-xl bg-gradient-to-br from-[#10b981] to-[#059669] text-white text-[13.5px] font-bold hover:opacity-90 transition cursor-pointer disabled:opacity-50 flex items-center justify-center gap-2"
                  @click="submitConsent(true)"
                >
                  <span v-if="isSubmittingConsent" class="w-4 h-4 border-2 border-white/40 border-t-white rounded-full animate-spin" />
                  <AppIcon v-else name="leaf" class="w-4 h-4" />
                  <span>{{ isSubmittingConsent ? 'Saving…' : 'Allow & Contribute' }}</span>
                </button>
              </div>

            </div>
          </Transition>
        </div>
      </Transition>
    </Teleport>
    </ClientOnly>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ layout: 'user', middleware: 'auth' })

const config = useRuntimeConfig()
const { clearSession } = useAuthSession()

// Where to send the user when their token is rejected (adjust to your login page)
const LOGIN_ROUTE = '/login'

// ── Request headers ───────────────────────────────────
// $fetch only adds `Accept: application/json` for plain-object bodies, so FormData
// requests went out as `Accept: */*` and Laravel tried to redirect to route('login')
// (→ 500 "Route [login] not defined"). Always send Accept explicitly.
function authHeaders() {
  return {
    Accept: 'application/json',
    Authorization: `Bearer ${localStorage.getItem('token')}`,
  }
}

function getErrorStatus(error: any): number | undefined {
  return error?.status ?? error?.statusCode ?? error?.response?.status
}

// Token rejected → stop everything, clear the dead session, go to login
async function handleAuthExpired() {
  closeCamera()
  clearSession()
  await navigateTo(LOGIN_ROUTE)
}

// ── Subscription / quota state ────────────────────────
const firstName        = ref('User')
const isSubscribed     = ref(false)
const remainingScans   = ref<number | null>(null)
const canScan          = ref(true)
const showUpgradeModal = ref(false)

// ── Data consent modal ────────────────────────────────
const showConsentModal    = ref(false)
const isSubmittingConsent = ref(false)

/**
 * Show the consent modal only if the user has NEVER explicitly answered.
 *
 * The DB column `allow_data_training` defaults to FALSE, so checking it never
 * triggers the modal. The real "never answered" signal is
 * `data_training_consented_at` being null — it is only written when the user
 * explicitly chooses Allow or Decline.
 */
function maybeShowConsentModal() {
  // Already shown this session — skip
  if (sessionStorage.getItem('consent_modal_shown')) return

  const stored = localStorage.getItem('user')
  if (!stored) return
  try {
    const u = JSON.parse(stored)
    // data_training_consented_at is null / missing → never answered → show modal
    if (!u.data_training_consented_at) {
      showConsentModal.value = true
      sessionStorage.setItem('consent_modal_shown', '1')
    }
  } catch {}
}

async function submitConsent(allow: boolean) {
  isSubmittingConsent.value = true
  try {
    await $fetch<any>(`${config.public.apiBase}/user/consent`, {
      method: 'PUT',
      headers: authHeaders(),
      body: { allow_data_training: allow },
    })
    // Update the stored user so the modal never re-fires
    const stored = localStorage.getItem('user')
    if (stored) {
      const u = JSON.parse(stored)
      u.allow_data_training = allow
      // Stamp consented_at so maybeShowConsentModal never fires again
      u.data_training_consented_at = new Date().toISOString()
      localStorage.setItem('user', JSON.stringify(u))
    }
  } catch (err: any) {
    console.error('Failed to update consent:', err)
    if (getErrorStatus(err) === 401) {
      await handleAuthExpired()
      return
    }
  } finally {
    isSubmittingConsent.value = false
    showConsentModal.value = false
  }
}

async function loadSubscriptionInfo() {
  const storedUser = localStorage.getItem('user')
  if (storedUser) {
    try {
      const u = JSON.parse(storedUser)
      firstName.value = u.first_name || u.name?.split(' ')[0] || u.username || 'User'
      if (typeof u.is_subscribed !== 'undefined') isSubscribed.value = !!u.is_subscribed
      if (typeof u.remaining_scans !== 'undefined') remainingScans.value = u.remaining_scans
      if (typeof u.can_scan !== 'undefined') canScan.value = !!u.can_scan
    } catch (e) {}
  }

  if (localStorage.getItem('token')) {
    try {
      const data: any = await $fetch(`${config.public.apiBase}/subscription/status`, {
        headers: authHeaders(),
      })
      isSubscribed.value = !!data.is_subscribed
      remainingScans.value = data.remaining_scans
      canScan.value = !!data.can_scan

      if (storedUser) {
        const u = JSON.parse(storedUser)
        u.is_subscribed = data.is_subscribed
        u.remaining_scans = data.remaining_scans
        u.can_scan = data.can_scan
        localStorage.setItem('user', JSON.stringify(u))
      }
    } catch (e: any) {
      console.warn('Failed to load subscription status:', e)
      // A dead token means the cached badge above is stale → force re-login
      if (getErrorStatus(e) === 401) await handleAuthExpired()
    }
  }
}

// Notify this page (and any other listener, e.g. the layout) that quota changed.
// The listener below calls loadSubscriptionInfo, so don't call it directly as well.
function notifySubscriptionUpdated() {
  window.dispatchEvent(new CustomEvent('subscription-updated'))
}

function checkScanEligibility(): boolean {
  if (isSubscribed.value) return true
  if (canScan.value && (remainingScans.value === null || remainingScans.value > 0)) {
    return true
  }
  showUpgradeModal.value = true
  return false
}

onMounted(() => {
  loadSubscriptionInfo()
  window.addEventListener('subscription-updated', loadSubscriptionInfo)
  // Silently wake Render ML and pre-load models while user picks/captures an image
  if (localStorage.getItem('token')) {
    $fetch(`${config.public.apiBase}/scans/warmup`, {
      method: 'POST',
      headers: authHeaders(),
    }).catch(() => {})
  }
})

onUnmounted(() => {
  window.removeEventListener('subscription-updated', loadSubscriptionInfo)
  closeCamera()
  revokePreviewUrl()
})

// ── Upload state ─────────────────────────────────────
const fileInput    = ref<HTMLInputElement | null>(null)
const previewUrl   = ref<string | null>(null)
const isDragging   = ref(false)
const isAnalyzing  = ref(false)
const selectedFile = ref<File | null>(null)
const result       = ref<any>(null)
const uploadError  = ref<string | null>(null)
const duplicateErrorType = ref<'duplicate_image' | 'specimen_unlocked' | null>(null)
const duplicateSpeciesName = ref<string>('')
const mycodexReward = ref<any>(null)
const scanReward = ref<any>(null)

// ── Camera / auto-scan capture state ──────────────────
const isCameraOpen = ref(false)
const videoRef = ref<HTMLVideoElement | null>(null)
let mediaStream: MediaStream | null = null

type CameraDetectionState = 'scanning' | 'not_mushroom' | 'mushroom' | 'error'
const cameraDetectionState = ref<CameraDetectionState>('scanning')
const isCapturing = ref(false)
const scanStatus = ref('')
const scanStatusType = ref<'info' | 'error'>('info')

let cameraSessionId = 0
let autoScanTimer: ReturnType<typeof setTimeout> | null = null
let autoScanAbortController: AbortController | null = null
let isAutoScanRunning = false

function setStatus(msg: string, type: 'info' | 'error' = 'info') {
  scanStatus.value = msg
  scanStatusType.value = type
}

// ── Geolocation state ─────────────────────────────────
const userLat = ref<number | null>(null)
const userLng = ref<number | null>(null)
const locationName = ref<string | null>(null)
const isLocating = ref(false)
const geoError = ref<string | null>(null)
const lastScanId = ref<number | null>(null)
const isSavingLocation = ref(false)
const locationSaved = ref(false)

// 'gps' = device location right now, 'manual' = coordinates typed in by the user
const locationMode = ref<'gps' | 'manual'>('gps')
const manualLat = ref('')
const manualLng = ref('')
const manualError = ref<string | null>(null)
const isResolvingName = ref(false)

// True when the user has pinned a manual location that must not be overwritten by GPS
const hasManualPin = () => locationMode.value === 'manual' && userLat.value !== null

// Reverse geocode coordinates to a readable place name (needs internet; returns null if unavailable)
async function reverseGeocode(lat: number, lng: number): Promise<string | null> {
  try {
    const res = await fetch(`https://nominatim.openstreetmap.org/reverse?lat=${lat}&lon=${lng}&format=json`)
    if (!res.ok) return null
    const geoData = await res.json()
    const addr = geoData.address || {}

    // In OpenStreetMap (Philippines), barangay is mapped to quarter, suburb, neighbourhood, village, city_district, or hamlet
    let barangay = addr.quarter || addr.suburb || addr.neighbourhood || addr.village || addr.city_district || addr.hamlet || ''
    if (barangay && !/^brgy|^barangay/i.test(barangay)) {
      barangay = `Brgy. ${barangay}`
    }

    const city = addr.city || addr.town || addr.municipality || addr.county || ''
    const state = addr.state || addr.region || addr.province || ''
    const country = addr.country || ''

    return [barangay, city, state, country].filter(Boolean).join(', ') || geoData.display_name || null
  } catch (e) {
    console.warn('Reverse geocoding failed:', e)
    return null
  }
}

// ── Manual coordinates (pin the real pick location, e.g. mushroom found offline in the mountains) ──
// Accepts decimal degrees (14.5995, -120.98) or degrees/minutes/seconds (14°35'58"N)
function parseCoordinate(raw: string): number | null {
  const s = raw.trim().toUpperCase().replace(/[°º'′’"″”]/g, ' ')
  if (!s) return null
  const hemi = /[NSEW]/.exec(s)?.[0]
  const parts = s.replace(/[NSEW]/g, ' ').trim().split(/[\s,]+/).filter(Boolean)
  if (parts.length === 0 || parts.length > 3) return null
  const nums = parts.map(Number)
  if (nums.some(n => !Number.isFinite(n))) return null
  const [d, m = 0, sec = 0] = nums as [number, number?, number?]
  if (parts.length > 1 && (m < 0 || m >= 60 || sec < 0 || sec >= 60)) return null
  let value = Math.abs(d) + m / 60 + sec / 3600
  if (d < 0 || hemi === 'S' || hemi === 'W') value = -value
  return value
}

// Pasting "lat, lng" (e.g. copied from Google Maps) into the latitude box fills both fields
function onCoordPaste(e: ClipboardEvent) {
  const text = e.clipboardData?.getData('text') ?? ''
  const m = text.match(/^\s*(-?\d+(?:\.\d+)?)\s*[,;\s]\s*(-?\d+(?:\.\d+)?)\s*$/)
  if (m) {
    e.preventDefault()
    manualLat.value = m[1]!
    manualLng.value = m[2]!
  }
}

async function applyManualCoordinates() {
  manualError.value = null
  const lat = parseCoordinate(manualLat.value)
  const lng = parseCoordinate(manualLng.value)
  if (lat === null || lng === null) {
    manualError.value = 'Enter valid numbers for both latitude and longitude.'
    return
  }
  if (lat < -90 || lat > 90) {
    manualError.value = 'Latitude must be between -90 and 90.'
    return
  }
  if (lng < -180 || lng > 180) {
    manualError.value = 'Longitude must be between -180 and 180.'
    return
  }

  locationMode.value = 'manual'
  geoError.value = null
  userLat.value = Number(lat.toFixed(7))
  userLng.value = Number(lng.toFixed(7))
  locationSaved.value = false
  locationName.value = null

  // Try to name the place (works when you're back online at home; silently skipped otherwise)
  isResolvingName.value = true
  locationName.value = await reverseGeocode(userLat.value, userLng.value)
  isResolvingName.value = false
}

function selectManualMode() {
  locationMode.value = 'manual'
  geoError.value = null
  if (userLat.value !== null && !manualLat.value) {
    manualLat.value = userLat.value.toFixed(6)
    manualLng.value = userLng.value!.toFixed(6)
  }
}

// ── Geolocation helpers ───────────────────────────────
function fetchUserLocation(): Promise<void> {
  return new Promise((resolve) => {
    if (!navigator.geolocation) {
      geoError.value = 'Geolocation not supported'
      resolve()
      return
    }

    isLocating.value = true
    geoError.value = null
    locationMode.value = 'gps'
    manualError.value = null

    navigator.geolocation.getCurrentPosition(
      async (position) => {
        userLat.value = position.coords.latitude
        userLng.value = position.coords.longitude
        isLocating.value = false
        locationSaved.value = false

        // Fetch location name via OpenStreetMap Nominatim reverse geocoding API
        locationName.value = await reverseGeocode(userLat.value, userLng.value)
        resolve()
      },
      (err) => {
        isLocating.value = false
        switch (err.code) {
          case err.PERMISSION_DENIED:
            geoError.value = 'Location permission denied'
            break
          case err.POSITION_UNAVAILABLE:
            geoError.value = 'Location unavailable'
            break
          case err.TIMEOUT:
            geoError.value = 'Location request timed out'
            break
          default:
            geoError.value = 'Could not get location'
        }
        resolve()
      },
      {
        enableHighAccuracy: true,
        timeout: 10000,
        maximumAge: 60000 // Cache location for 1 min
      }
    )
  })
}

// Build map URL dynamically from user's real coordinates
const mapEmbedUrl = computed(() => {
  const lat = userLat.value ?? 14.5995  // fallback only if geo fails
  const lng = userLng.value ?? 120.9842
  const delta = 0.01 // tighter zoom around the user's actual position
  const bbox = `${lng - delta},${lat - delta},${lng + delta},${lat + delta}`
  return `https://www.openstreetmap.org/export/embed.html?bbox=${bbox}&layer=mapnik&marker=${lat},${lng}`
})

// ── Save location to backend ──────────────────────────
async function saveLocation() {
  // In manual mode, make sure what's typed in the boxes is what gets saved
  if (locationMode.value === 'manual' && manualLat.value.trim() && manualLng.value.trim()) {
    const typedLat = parseCoordinate(manualLat.value)
    const typedLng = parseCoordinate(manualLng.value)
    const changed = typedLat === null || typedLng === null
      || Number(typedLat.toFixed(7)) !== userLat.value || Number(typedLng.toFixed(7)) !== userLng.value
    if (changed) {
      await applyManualCoordinates()
      if (manualError.value) return
    }
  }

  if (userLat.value === null || userLng.value === null || !lastScanId.value) return

  isSavingLocation.value = true
  try {
    await $fetch(`${config.public.apiBase}/scans/${lastScanId.value}/location`, {
      method: 'PATCH',
      headers: authHeaders(),
      body: {
        latitude: userLat.value,
        longitude: userLng.value,
        location_name: locationName.value,
        location_source: locationMode.value,
      },
    })
    locationSaved.value = true
  } catch (error: any) {
    console.error('Failed to save location:', error)
    if (getErrorStatus(error) === 401) {
      await handleAuthExpired()
      return
    }
    alert('Failed to save location. Please try again.')
  } finally {
    isSavingLocation.value = false
  }
}

// ── Camera ────────────────────────────────────────────
function stopAutoScan() {
  if (autoScanTimer) {
    clearTimeout(autoScanTimer)
    autoScanTimer = null
  }
  if (autoScanAbortController) {
    autoScanAbortController.abort()
    autoScanAbortController = null
  }
  isAutoScanRunning = false
}

function scheduleAutoScan(delayMs = 1200) {
  if (!isCameraOpen.value || isCapturing.value || isAutoScanRunning || autoScanTimer !== null) {
    return
  }
  const session = cameraSessionId
  autoScanTimer = setTimeout(() => {
    autoScanTimer = null
    void runAutoScanCycle(session)
  }, delayMs)
}

async function openCamera() {
  if (!checkScanEligibility()) return

  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'environment' }
    })
    stopAutoScan()
    cameraSessionId += 1
    mediaStream = stream
    cameraDetectionState.value = 'scanning'
    isCameraOpen.value = true
    setStatus('Checking subject...')

    // Start fetching GPS in parallel so camera scans get a location too
    // (skipped if the user already pinned a manual location)
    if (!hasManualPin()) fetchUserLocation()

    nextTick(() => {
      if (videoRef.value) videoRef.value.srcObject = stream
      scheduleAutoScan(300)
    })
  } catch (error) {
    console.error('Error accessing camera:', error)
    alert('Could not access camera. Please ensure permissions are granted.')
  }
}

function closeCamera() {
  cameraSessionId += 1
  stopAutoScan()
  if (mediaStream) {
    mediaStream.getTracks().forEach(track => track.stop())
    mediaStream = null
  }
  isCameraOpen.value = false
  isCapturing.value = false
  cameraDetectionState.value = 'scanning'
  setStatus('')
}

function grabFrame(video: HTMLVideoElement, maxWidth?: number, quality = 0.85): Promise<Blob | null> {
  const scale = maxWidth && video.videoWidth > maxWidth ? maxWidth / video.videoWidth : 1
  const canvas = document.createElement('canvas')
  canvas.width = Math.max(1, Math.round(video.videoWidth * scale))
  canvas.height = Math.max(1, Math.round(video.videoHeight * scale))
  const ctx = canvas.getContext('2d')
  if (!ctx) return Promise.resolve(null)
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height)
  return new Promise(resolve => canvas.toBlob(resolve, 'image/jpeg', quality))
}

// Background loop: checks live frames via /scans/preview (no quota spent)
async function runAutoScanCycle(session: number) {
  if (session !== cameraSessionId || !isCameraOpen.value || isCapturing.value || isAutoScanRunning) {
    return
  }

  const video = videoRef.value
  if (!video || video.readyState < 2 || !video.videoWidth || !video.videoHeight) {
    scheduleAutoScan(250)
    return
  }

  isAutoScanRunning = true
  const controller = new AbortController()
  autoScanAbortController = controller
  let nextDelayMs: number | null = null

  try {
    const blob = await grabFrame(video, 512, 0.75)
    if (session !== cameraSessionId || !isCameraOpen.value || isCapturing.value) return
    if (!blob) {
      nextDelayMs = 500
      return
    }

    const file = new File([blob], 'preview.jpg', { type: 'image/jpeg' })
    const formData = new FormData()
    formData.append('image', file)

    const preview = await $fetch<any>(`${config.public.apiBase}/scans/preview`, {
      method: 'POST',
      headers: authHeaders(),
      body: formData,
      signal: controller.signal,
    })

    if (session !== cameraSessionId || !isCameraOpen.value || isCapturing.value) return

    const isMushroom = typeof preview.is_mushroom === 'boolean'
      ? preview.is_mushroom
      : preview.result_classification !== 'not_mushroom'

    if (!isMushroom) {
      cameraDetectionState.value = 'not_mushroom'
      setStatus(preview.label || 'subject not mushroom', 'error')
    } else {
      cameraDetectionState.value = 'mushroom'
      setStatus(preview.label || 'subject is mushroom', 'info')
    }

    nextDelayMs = 1200
  } catch (error: any) {
    if (controller.signal.aborted || error?.name === 'AbortError') return
    if (session !== cameraSessionId || !isCameraOpen.value) return

    const status = getErrorStatus(error)
    if (status === 401) {
      closeCamera()
      await handleAuthExpired()
      return
    }

    if (!status || status === 502 || status === 503 || status === 504) {
      cameraDetectionState.value = 'scanning'
      setStatus('Waking scanner AI... Hold steady')
      nextDelayMs = 3000
    } else {
      cameraDetectionState.value = 'error'
      setStatus('Auto-scan paused — retrying...', 'error')
      nextDelayMs = 2500
    }
  } finally {
    if (autoScanAbortController === controller) {
      autoScanAbortController = null
    }
    isAutoScanRunning = false
    if (nextDelayMs !== null && session === cameraSessionId && isCameraOpen.value && !isCapturing.value) {
      scheduleAutoScan(nextDelayMs)
    }
  }
}

// Shutter button: enabled once auto-scan confirms a mushroom; saves full-resolution scan
async function captureAndAnalyze() {
  if (isCapturing.value || cameraDetectionState.value !== 'mushroom') return

  const video = videoRef.value
  if (!video || !video.videoWidth) {
    setStatus('Camera not ready yet', 'error')
    return
  }

  stopAutoScan()
  isCapturing.value = true
  setStatus('Capturing & saving result...')

  try {
    const blob = await grabFrame(video)
    if (!blob) throw new Error('Failed to capture frame')
    const file = new File([blob], 'scan.jpg', { type: 'image/jpeg' })

    if (!isCameraOpen.value) return

    await saveFinalScan(file)
    closeCamera()
    // Show consent modal once after the first successful scan
    setTimeout(maybeShowConsentModal, 800)
  } catch (error: any) {
    console.error('Capture failed:', error)
    const status = getErrorStatus(error)

    // Token rejected → stop and send to login
    if (status === 401) {
      closeCamera()
      await handleAuthExpired()
      return
    }

    // Backend rejected it (re-check at save time) → nothing saved, resume auto-scan
    if (error?.data?.error === 'NOT_MUSHROOM') {
      cameraDetectionState.value = 'not_mushroom'
      setStatus('subject not mushroom', 'error')
      return
    }

    // Duplicate image rejected
    if (error?.data?.error === 'DUPLICATE_IMAGE') {
      closeCamera()
      duplicateErrorType.value = 'duplicate_image'
      uploadError.value = error?.data?.message || 'This exact photo has already been scanned. Duplicate scans of the same image are not permitted.'
      return
    }

    // Specimen already unlocked in MycoDex
    if (error?.data?.error === 'SPECIMEN_ALREADY_UNLOCKED') {
      closeCamera()
      duplicateErrorType.value = 'specimen_unlocked'
      duplicateSpeciesName.value = error?.data?.species_name || ''
      uploadError.value = error?.data?.message || 'You have already discovered and unlocked this specimen in your MycoDex.'
      return
    }

    // Free-tier limit reached
    if (error?.data?.error === 'SCAN_LIMIT_REACHED' || status === 403) {
      closeCamera()
      canScan.value = false
      remainingScans.value = 0
      showUpgradeModal.value = true
      return
    }

    cameraDetectionState.value = 'error'
    setStatus('Could not save scan. Re-scanning...', 'error')
  } finally {
    isCapturing.value = false
    if (isCameraOpen.value) {
      scheduleAutoScan(1200)
    }
  }
}

function buildScanResult(data: any) {
  return resolveSpeciesBrief(data)
}

async function saveFinalScan(file: File) {
  const formData = new FormData()
  formData.append('image', file)

  // Include GPS coordinates & location name if available
  if (userLat.value !== null && userLng.value !== null) {
    formData.append('latitude', String(userLat.value))
    formData.append('longitude', String(userLng.value))
    formData.append('location_source', locationMode.value)
    if (locationName.value) {
      formData.append('location_name', locationName.value)
    }
  }

  const data = await $fetch<any>(`${config.public.apiBase}/scans`, {
    method: 'POST',
    headers: authHeaders(),
    body: formData,
  })

  // Store the scan ID so "Save location" works after a camera scan
  lastScanId.value = data.id
  locationSaved.value = false

  // The saved scan counts against the quota, so refresh it
  notifySubscriptionUpdated()

  selectedFile.value = null
  loadPreview(file)
  result.value = buildScanResult(data)
  mycodexReward.value = data.mycodex_reward || null
  scanReward.value = data.reward || null
  if (data.reward?.points_earned > 0) {
    setStatus(`+${data.reward.points_earned} reward points earned for contributing your scan!`)
  }
}

// ── Upload handlers ───────────────────────────────────
function revokePreviewUrl() {
  if (previewUrl.value && previewUrl.value.startsWith('blob:')) {
    URL.revokeObjectURL(previewUrl.value)
  }
}

function handleFileChange(e: Event) {
  const input = e.target as HTMLInputElement
  const file = input.files?.[0]
  input.value = '' // allow re-selecting the same file cleanly
  if (!checkScanEligibility()) return
  if (file) {
    uploadError.value = null
    duplicateErrorType.value = null
    duplicateSpeciesName.value = ''
    selectedFile.value = file
    loadPreview(file)
  }
}
function handleDrop(e: DragEvent) {
  isDragging.value = false
  if (!checkScanEligibility()) return
  const file = e.dataTransfer?.files?.[0]
  if (file) {
    uploadError.value = null
    duplicateErrorType.value = null
    duplicateSpeciesName.value = ''
    selectedFile.value = file
    loadPreview(file)
  }
}
function loadPreview(file: File) {
  const objectUrl = URL.createObjectURL(file)
  const img = new Image()
  img.onload = () => {
    revokePreviewUrl()
    previewUrl.value = objectUrl
  }
  img.onerror = () => {
    URL.revokeObjectURL(objectUrl)
    revokePreviewUrl()
    previewUrl.value = null
    selectedFile.value = null
    const isHeic = ['image/heic', 'image/heif'].includes(file.type.toLowerCase()) || /\.(heic|heif)$/i.test(file.name)
    uploadError.value = isHeic
      ? 'HEIC/HEIF photos are not supported for preview. Please choose a JPG, PNG, or WebP image.'
      : 'Unable to preview that file. Please choose a valid JPG, PNG, or WebP image.'
  }
  img.src = objectUrl
}
function onPreviewError() {
  revokePreviewUrl()
  previewUrl.value = null
  selectedFile.value = null
  uploadError.value = 'Unable to preview that image. Please choose a valid JPG, PNG, or WebP image.'
}
function clearImage() {
  revokePreviewUrl()
  previewUrl.value = null
  selectedFile.value = null
  result.value = null
  mycodexReward.value = null
  scanReward.value = null
  uploadError.value = null
  duplicateErrorType.value = null
  duplicateSpeciesName.value = ''
  lastScanId.value = null
  locationSaved.value = false
  if (fileInput.value) fileInput.value.value = ''
}

async function analyzeImage() {
  if (!selectedFile.value) return
  if (!checkScanEligibility()) return

  isAnalyzing.value = true
  result.value = null
  mycodexReward.value = null
  scanReward.value = null
  uploadError.value = null
  duplicateErrorType.value = null
  duplicateSpeciesName.value = ''
  lastScanId.value = null
  locationSaved.value = false

  // Wait for GPS so the coordinates actually make it into the request.
  // Skipped when the user manually pinned the real pick location (e.g. mushroom was
  // picked in the mountains and is being scanned later at home).
  if (!hasManualPin()) await fetchUserLocation()

  try {
    const formData = new FormData()
    formData.append('image', selectedFile.value)

    // Include coordinates & location name if available (GPS or manually pinned)
    if (userLat.value !== null && userLng.value !== null) {
      formData.append('latitude', String(userLat.value))
      formData.append('longitude', String(userLng.value))
      formData.append('location_source', locationMode.value)
      if (locationName.value) {
        formData.append('location_name', locationName.value)
      }
    }

    // Send to backend
    const data = await $fetch<any>(`${config.public.apiBase}/scans`, {
      method: 'POST',
      headers: authHeaders(),
      body: formData,
    })

    // Store the scan ID so we can update location later
    lastScanId.value = data.id

    // Update quota count
    notifySubscriptionUpdated()

    // Map result from backend to UI state
    result.value = buildScanResult(data)
    mycodexReward.value = data.mycodex_reward || null
    scanReward.value = data.reward || null
    if (data.reward?.points_earned > 0) {
      setStatus(`+${data.reward.points_earned} reward points earned for contributing your scan!`)
    } else if (data.already_unlocked) {
      setStatus('Specimen identified! Already unlocked in your MycoDex (+0 duplicate discovery points).')
    }

    // Show consent modal once after the first successful scan
    setTimeout(maybeShowConsentModal, 800)
  } catch (error: any) {
    console.error('Scan upload failed:', error)
    const status = getErrorStatus(error)
    if (status === 401) {
      await handleAuthExpired()
    } else if (error?.data?.error === 'NOT_MUSHROOM') {
      // Backend rejected it before saving: nothing stored, no quota used
      uploadError.value = 'No mushroom detected. Please upload a clearer picture of a mushroom.'
    } else if (error?.data?.error === 'DUPLICATE_IMAGE') {
      duplicateErrorType.value = 'duplicate_image'
      uploadError.value = error?.data?.message || 'This exact photo has already been scanned. Duplicate scans of the same image are not permitted.'
    } else if (error?.data?.error === 'SPECIMEN_ALREADY_UNLOCKED') {
      duplicateErrorType.value = 'specimen_unlocked'
      duplicateSpeciesName.value = error?.data?.species_name || ''
      uploadError.value = error?.data?.message || 'You have already discovered and unlocked this specimen in your MycoDex.'
    } else if (error?.data?.error === 'SCAN_LIMIT_REACHED' || status === 403) {
      canScan.value = false
      remainingScans.value = 0
      showUpgradeModal.value = true
    } else {
      uploadError.value = error?.data?.message || 'Failed to analyze the image. The AI classification service may be waking up or temporarily unavailable — please try again in a moment.'
    }
  } finally {
    isAnalyzing.value = false
  }
}
</script>